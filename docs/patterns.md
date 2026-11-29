# Patrones y fundamentos del curso

La tabla vincula las diapositivas locales del docente con código que se ejecuta. Las diapositivas justifican los conceptos; las clases concretas son decisiones de SIMRA.

| Material | Concepto | Evidencia en código |
|---|---|
| `patrones01.pdf` | Clasificación y finalidad GoF | Selección de cinco patrones creacionales |
| `patrones02.pdf` | Factory Method | `OrderCreator::create` delega `make()` virtual a `DeliveryOrderCreator` o `RestockOrderCreator` |
| `patrones03.pdf` | Singleton | `SimulationLogger::instance`, copia prohibida y lock de eventos |
| `patrones04.pdf` | Builder | `ScenarioBuilder`, builders básico/industrial y `ScenarioDirector` |
| `patrones05.pdf` | Abstract Factory | `equipmentFactory` selecciona una implementación de `EquipmentFactory`; `WarehouseState` crea `Robot` y `ChargingStation` mediante esa interfaz y la estación comprueba compatibilidad |
| `patrones06.pdf` | Prototype | `simra_compare` usa `Prototype<Scenario>::clone` para derivar una flota de tres robots sin alterar el escenario base de dos robots |
| `polimorfismo1.pdf` | Sobrecarga | `Position::operator+`, `operator==`, `operator<<` |
| `polimorfismo2.pdf` | Virtual/override | `Robot`, `Order` y `ChargingStation` con destructores virtuales; implementaciones concretas |
| `functor.pdf` | `operator()` | `RobotWorker`, `OrderPriorityComparator`, `RobotCompatibility` |
| `multihilo.pdf` | Hilos y exclusión | `std::thread`, mutex central, `std::lock_guard` |
| `multihilo2.pdf` | Vida y coordinación | `joinable`, `join`, `get_id`, `unique_lock`, `condition_variable` |
| `multihilo3.pdf` | Invocables | Worker functor y lambda del generador |

`Matrix<T>` abstrae una cuadrícula con acceso validado. `ThreadSafeQueue<T>` tiene `push`, `tryPop`, `waitPop`, `close` y `size`; el logger la usa para entregar eventos al hilo Qt. La cola no decide asignaciones: pedidos se seleccionan por prioridad y compatibilidad bajo la transacción del estado.

Los productos de fábrica tienen comportamiento virtual real y se usan mediante punteros base. El Builder construye escenarios programáticos para pruebas e integración y valida el producto al devolverlo; las cuatro demostraciones de la interfaz se cargan desde JSON. El Prototype copia solo datos de configuración al preparar la variante del programa de comparación. El Singleton se limita al logger para no convertir todo el dominio en estado global.

La pestaña **Patrones** de la aplicación resume el problema que resuelve cada patrón y las clases que permiten localizarlo durante la sustentación.

## Peso real en SIMRA

| Patrón | Dónde aporta | Límite que conviene explicar |
|---|---|---|
| Abstract Factory | Construcción de robots y cargadores compatibles en `WarehouseState` | La selección inicial de familia sigue dependiendo del tipo configurado en el escenario. |
| Factory Method | Creación de pedidos de entrega y reposición en demostraciones y generación automática | Las variantes actuales difieren sobre todo en su tipo y destino; añadir otra exige un creador nuevo. |
| Singleton | Registro compartido de eventos de varios hilos | El acceso global simplifica el registro, pero dificulta sustituirlo por un doble en pruebas. |
| Builder | Escenarios programáticos reutilizados en pruebas e integración | La interfaz carga sus cuatro escenarios desde JSON; Builder no participa en esa carga. |
| Prototype | Variante independiente de tres robots en `simra_compare` | `Scenario` es un tipo concreto y copiable; aquí la ventaja frente a una copia ordinaria es limitada. |

La exposición debe dedicar más tiempo a los patrones que gobiernan el flujo normal y presentar Builder y Prototype como herramientas auxiliares, sin atribuirles tareas que no realizan.
