# DEFINIR UN PROTOCOLO DE COMUNICACIÓN


sequenceDiagram
participant C as Cliente
participant S as Servidor

    C->>S: Establece conexión
    C->>S: {"tipo_operacion": "calculo", "parametros": [15, 3], "operacion": "division"}
    
    S->>S: Valida parámetros
    S->>S: Ejecuta cálculo
    
    alt Operación exitosa
        S->>C: {"estado": "exito", "valor_calculado": 5, "tipo_resultado": "entero"}
    else Error en cálculo
        S->>C: {"estado": "error", "codigo_error": "DIV_CERO", "descripcion": "Operación no válida: división por cero"}
    end
    
    C->>S: {"tipo_operacion": "finalizar"}
    S->>C: {"estado": "exito", "mensaje_despedida": "Conexión finalizada"}
