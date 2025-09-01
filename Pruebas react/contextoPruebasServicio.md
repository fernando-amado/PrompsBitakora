Usando el sistema de generación de pruebas TDD, crea una prueba para:

**Variables:**

- nombre_componente: "SeccionLiquidacion"
- endpoint_api: "API/Liquidacion/GenerarEmpleado"
- test_id_boton: "btn-generar-liquidacion"

- payload_campo: "idEmpleado"
- descripcion_prueba: "debe generar la liquidacion del empleado cuando se le de click al boton"
- accion_boton: "generar liquidacion"
- funcion_reemplazo_id: "reemplazarIdEmpleado"

**Contexto del Proyecto:**
Sistema de gestión de empleados con React + Vitest, usando MSW para mocks y React Testing Library
