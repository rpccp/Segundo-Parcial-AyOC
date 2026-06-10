## Ejercicio 1

Primero que nada, solicitar y recurso_listo son syscalls, con lo cual van a poder ser llamadas por tareas de usuarios, pero en el fondo van a ser atendidas por el kernel, comenzamos definiendo dos nuevas entradas en la IDT:

```c
void idt_init()
{
  // Excepciones
  IDT_ENTRY0(0);
  ...

  // Syscalls
  IDT_ENTRY3(88);
  IDT_ENTRY3(90); // Syscall solicitar
  IDT_ENTRY3(91); // Syscall recurso_listo
  IDT_ENTRY3(98);
}
```

Estas syscalls las vamos a implementar de la siguiente manera;
Y, para la syscall solicitar, establecemos pasar el parametro del tipo de recurso por ECX:

```ASM
extern solicitar
extern recurso_listo


;solicitar
global _isr90

_isr90:
    pushad

    push ecx
    call solicitar ;La logica principal se la dejamos a solicitar, que la vamos a implementar mas adelante
    add esp,4

    popad
    iret

;recurso_listo
global isr_91

isr_91:
    pushad

    call recurso_listo ;La logica principal se la dejamos a recurso_listo, que la vamos a implementar mas adelante

    popad
    iret

```

```C
typedef struct {
int16_t selector;
task_state_t state;

// Agregado para resolver el mecanismo propuesto
recurso_t produced_resource;    // Es el recurso que la tarea puede producir
uint8_t producing_resources_for;    // Es a quién le esta produciendo el recurso actualmente la tarea
recurso_t resource_needed;  // Es el recurso que actualmente esta necesitando la tarea. Será valido solo cuando state sea igual a TASK_WAITING_FOR_RESOURCE
} sched_entry_t;


typedef enum {
  TASK_SLOT_FREE,
  TASK_RUNNABLE,
  TASK_PAUSED,

// Agregado para resolver el mecanismo propuesto

  TASK_WAITING_FOR_RESOURCE //Este nuevo estado indica que la tarea esta bloqueada, esperando un recurso
} task_state_t;
```
Con esto, paso a implementar las funciones solicitar y recurso_listo

```C
void solicitar(recurso_t recurso){

    sched_entry_t tarea_actual = sched_tasks[current_task];

    tarea_actual.resource_needed = resource;

    // Tomamos la tarea que llamo la syscall y marcamos que necesita el recurso pasado por parametro, y la bloqueamos marcando su estado como TASK_WAITING_FOR_RESOURCE

    tarea_actual.state = WAITING_FOR_RESOURCE;

    task_id_t tarea_a_solicitar_id = hay_tarea_disponible_para_recurso(recurso);

    // Luego vemos si hay una tarea disponible y pausada para proveernos nuestro recurso. Si la hay, la ponemos a correr y esperamos a que nos lo brinde

    if (tarea_a_solicitar_id) {
        sched_entry_t tarea_a_solicitar = sched_tasks[tarea_a_solicitar_id];

        tarea_a_solicitar.state = TASK_RUNNABLE;
    }

    // Si no hubiera una tarea disponible y pausada, mantenemos el estado WAITING_FOR_RESOURCE, con el recurso que esperamos, hasta que alguien nos lo brinde.

    return;
}


#define RESOURCE_PRODUCED_DIR 0x0AAAA000

#define RESOURCE_PRODUCED_TO_MOVE_DIR 0x0BBBB000


void recurso_listo(void){

    // Perdón si se dificulta entender esta parte

    sched_entry_t tarea_actual = sched_tasks[current_task];

    uint32_t cr3_tarea_actual = task_selector_to_cr3(tarea_actual.selector);

    // Tomamos el page directory de la tarea actual, y nos vamos a fijar si la page table correspondiente a 
    // la dirección virtual RESOURCE_PRODUCED_DIR está mapeada. Asumo que puede no estarlo

    pd_entry_t *page_dir_tarea_actual = (pd_entry_t *)CR3_TO_PAGE_DIR(cr3_tarea_actual);
    uint32_t page_dir_tarea_actual_index = VIRT_PAGE_DIR(RESOURCE_PRODUCED_DIR) >> 22;
    bool pt_tarea_actual_present = page_dir[page_dir_tarea_actual_index].attrs & 1;

    paddr_t phy_page_tarea_actual;

    if (pt_tarea_actual_present){
        pt_entry_t *page_table_tarea_actual = (pt_entry_t *)(page_dir[page_dir_tarea_actual_index].pt << 12);
        uint32_t page_table_tarea_actual_index = VIRT_PAGE_TABLE(RESOURCE_PRODUCED_DIR) >> 12;

        // Si la page table está, me fijo si la página correspondiente a la dirección virtual RESOURCE_PRODUCED_DIR está mapeada

        bool page_tarea_actual_present = page_table[page_table_tarea_actual_index].attrs & 1;

        if (page_tarea_actual_present){

            // Si lo está, tomamos la dirección física.

            phy_page_tarea_actual = (page_table_tarea_actual[page_table_tarea_actual_index].page << 12);
        }

        // Si la dirección virtual termina no estando mapeada, la mapeamos y ponemos su dirección física en 0
        else{
            phy_page_tarea_actual = next_free_user_page();

            // Acá mapeo al kernel la dirección física para poder ponerla en 0 fácilmente
            mmu_map_page(rcr3(), RESOURCE_PRODUCED_DIR, phy_page_tarea_actual , MMU_W | MMU_P);
            zero_page(RESOURCE_PRODUCED_DIR);
            // Luego desmapeo
            mmu_unmap_page(rcr3(), RESOURCE_PRODUCED_DIR);



            mmu_map_page(cr3_tarea_actual, RESOURCE_PRODUCED_DIR, phy_page_tarea_actual , MMU_U | MMU_W | MMU_P);
        }
    }
    else{
        phy_page_tarea_actual = next_free_user_page();

        // Acá mapeo al kernel la dirección física para poder ponerla en 0 fácilmente
        mmu_map_page(rcr3(), RESOURCE_PRODUCED_DIR, phy_page_tarea_actual , MMU_W | MMU_P);
        zero_page(RESOURCE_PRODUCED_DIR);
        // Luego desmapeo
        mmu_unmap_page(rcr3(), RESOURCE_PRODUCED_DIR);


        mmu_map_page(cr3_tarea_actual, RESOURCE_PRODUCED_DIR, phy_page_tarea_actual , MMU_U | MMU_W | MMU_P);
    }

    // Ahora, por cada tarea consumidora que esté esperando nuestro recurso, vamos a copiarle nuestros 4KB 


    task_id_t consumidora = hay_consumidora_esperando(tarea_actual.produced_resource);

    while(consumidora){

        // Al igual que antes, pero en la tarea consumidora, nos fijamos si tiene ahora la dirección RESOURCE_PRODUCED_TO_MOVE_DIR
        // mapeada. De no tenerla, la mapeamos.

        tarea_actual.producing_resources_for = consumidora;

        sched_entry_t tarea_consumidora = sched_tasks[para_quien_produce(current_task)];

        uint32_t cr3_tarea_consumidora = task_selector_to_cr3(tarea_consumidora.selector);

        pd_entry_t *page_dir_tarea_consumidora = (pd_entry_t *)CR3_TO_PAGE_DIR(cr3_tarea_consumidora);
        uint32_t page_dir_tarea_consumidora_index = VIRT_PAGE_DIR(RESOURCE_PRODUCED_TO_MOVE_DIR) >> 22;
        bool pt_tarea_consumidora_present = page_dir[page_dir_tarea_consumidora_index].attrs & 1;

        paddr_t phy_page_tarea_consumidora;

        if (pt_tarea_consumidora_present){
            pt_entry_t *page_table_tarea_consumidora = (pt_entry_t *)(page_dir[page_dir_tarea_consumidora_index].pt << 12);
            uint32_t page_table_tarea_consumidora_index = VIRT_PAGE_TABLE(RESOURCE_PRODUCED_TO_MOVE_DIR) >> 12;

            bool page_tarea_consumidora_present = page_table[page_table_tarea_consumidora_index].attrs & 1;

            if (page_tarea_consumidora_present){
                phy_page_tarea_consumidora = (page_table_tarea_consumidora[page_table_tarea_consumidora_index].page << 12);
            }
            else{
                phy_page_tarea_consumidora = next_free_user_page();

                // Acá mapeo al kernel la dirección física para poder ponerla en 0 fácilmente
                mmu_map_page(rcr3(), RESOURCE_PRODUCED_TO_MOVE_DIR, phy_page_tarea_consumidora , MMU_W | MMU_P);
                zero_page(RESOURCE_PRODUCED_TO_MOVE_DIR);
                // Luego desmapeo
                mmu_unmap_page(rcr3(), RESOURCE_PRODUCED_TO_MOVE_DIR);
                

                mmu_map_page(cr3_tarea_consumidora, RESOURCE_PRODUCED_TO_MOVE_DIR, phy_page_tarea_consumidora , MMU_U | MMU_W | MMU_P);
            }
        }
        else{
            phy_page_tarea_consumidora = next_free_user_page();

            // Acá mapeo en el kernel la dirección física para poder ponerla en 0 fácilmente
            mmu_map_page(rcr3(), RESOURCE_PRODUCED_TO_MOVE_DIR, phy_page_tarea_consumidora , MMU_W | MMU_P);
            zero_page(RESOURCE_PRODUCED_TO_MOVE_DIR);
            // Luego desmapeo
            mmu_unmap_page(rcr3(), RESOURCE_PRODUCED_TO_MOVE_DIR);


            mmu_map_page(cr3_tarea_consumidora, RESOURCE_PRODUCED_TO_MOVE_DIR, phy_page_tarea_consumidora , MMU_U | MMU_W | MMU_P);
        }

        // Luego simplemente copiamos lo que hay en la dirección fisica asociada a RESOURCE_PRODUCED_DIR en la tarea actual,
        // en la dirección física asociada a RESOURCE_PRODUCED_TO_MOVE_DIR en la tarea consumidora.

        copy_page(phy_page_tarea_consumidora, phy_page_tarea_actual);

        tarea_consumidora.state = TASK_RUNNABLE;

        consumidora = hay_consumidora_esperando(tarea_actual.produced_resource);
    }

    // Luego, cuando no nos quedan más tareas consumidoras esperando nuestro recurso, restauramos la tarea.

    restaurar_tarea(current_task);

    return;
}
```

Donde task_selector_to_cr3 es la función auxiliar definída de la siguiente manera, la cual obtiene el cr3 de una tarea dado un selector.

```C
paddr_t task_selector_to_cr3(uint16_t selector) {
    //Nos pasan un selector lo shifteo 3 veces a la derecha

    //Lo shifteo para obtener el indice de la gdt
    uint32_t gdt_index = (uint32_t)(selector >> 3);
    //a partir de eso obtengo el descriptor de la tss
    gdt_entry_t tss_descriptor = gdt[gdt_index];

    vaddr_t base_tss = (tss_descriptor.base_31_24 << 24)| (tss_descriptor.base_23_16 << 16) |(tss_descriptor.base_15_0);
    //armo la base de la tss
    tss_t* tss_target = (tss_t*)(base_tss);

    //Extraigo el campo del cr3
    paddr_t cr3 = tss_targer->cr3;

    return cr3;
}
```

## Ejercicio 2

```c
void restaurar_tarea(task_id_t id_tarea){

    sched_entry_t tarea = sched_tasks[id_tarea];

    uint32_t cr3_tarea = task_selector_to_cr3(tarea.selector);

    // Desmapeamos las páginas que mapeo la tarea cuando se ejecutó

    mmu_unmap_page(cr3_tarea, RESOURCE_PRODUCED_DIR);
    mmu_unmap_page(cr3_tarea, RESOURCE_PRODUCED_TO_MOVE_DIR);

    // La volvemos a pausar

    tarea.state = TASK_PAUSED;

    // Y por último, reinicializamos su tss

    tss_t tss = tss_create_user_task(task_code_start[id_tarea]);

    tss_set(tss, id_tarea);
}
```

La función restaurar_tarea se va a ejecutar después de que su recurso esté listo, y que se haya dado a todas las demás tareas que lo estaban necesitando.
Esto es porque, de la forma en la que implementé esta solución, cuando una tarea se pone a producir un recurso, cuando termina de producirlo, va a darselo a todas las tareas que lo estén esperándo.

## Ejercicio 3

```c
void idt_init()
{
  // Excepciones
  IDT_ENTRY0(0);
  ...

  IDT_ENTRY0(41); // Interrupción de arranque manual
}
```

```ASM
extern iniciar_produccion


global _isr41

_isr41:
    pushad

    call iniciar_produccion

    popad
    iret
```

```c
void iniciar_produccion(){

    recurso_t *recurso = (recurso_t *)0xFAFAFA;

    // Se que la tarea a la que se le da este recurso es a la que está actualmente en ejecución
    solicitar(*recurso);
}
```

## Ejercicio 4

Modificaría el sistema para almacenar qué recurso produce cada tarea y para llevar registro de qué tareas están esperando a que se liberen productoras de su recurso solicitado como ya lo hice al principio:

```C
typedef struct {
int16_t selector;
task_state_t state;

// Agregado para resolver el mecanismo propuesto
recurso_t produced_resource;// <--- Acá almaceno el recurso que produce la tarea.
uint8_t producing_resources_for;    // Es a quién le esta produciendo el recurso actualmente la tarea
recurso_t resource_needed;  // Es el recurso que actualmente esta necesitando la tarea. Será valido solo cuando state sea igual a TASK_WAITING_FOR_RESOURCE
} sched_entry_t;


typedef enum {
  TASK_SLOT_FREE,
  TASK_RUNNABLE,
  TASK_PAUSED,

// Agregado para resolver el mecanismo propuesto

  TASK_WAITING_FOR_RESOURCE //Este nuevo estado indica que la tarea esta bloqueada, esperando un recurso.
} task_state_t;
```

Creo entonces una función que se usaría para inicializar el recurso que produce cada tarea, la cual será utilizada a la hora de inicializar las tareas para darles su correspondiente recurso.

```c
void task_initialize_resource(task_id_t task_id, resource_t resource) {
  sched_tasks[task_id].produced_resource = resource;
}
```

Con esto, implemento las funciones dadas que usé:

```c
task_id_t hay_tarea_disponible_para_recurso(recurso_t recurso){

    for (int i = 0; i < MAX_TASKS; i++) {
        if ((sched_tasks[i].state == TASK_PAUSED) && (sched_tasks[i].produced_resource == recurso)){
            return i;
        }
    }
    return 0;
}

// Aclaración:
// Como sé que la tarea a la se le da el recurso en la interrupción del Kernel, es siempre la tarea
// actual que está corriendo, entonces nunca una tarea va a producir para el Kernel, sino para la tarea que
// estaba corriendo en el momento.
task_id_t para_quien_produce(task_id_t id_tarea){
    return sched_tasks[i].producing_resources_for;
}

void restaurar_tarea(task_id_t id_tarea) // Ya implementada en el Ejercicio 2

task_id_t hay_consumidora_esperando(recurso_t recurso){
    for (int i = 0; i < MAX_TASKS; i++) {
        if ((sched_tasks[i].state == TASK_WAITING_FOR_RESOURCE) && (sched_tasks[i].resource_needed == recurso)){
            return i;
        }
    }
    return 0;
}
```