# Entrega #5 Semana 7

### Division de Actividades:

|   Integrante                     | Entrega 5  |
|----------------------------------|------------|
| Jhon Fredy Guzmán Caicedo        | Implementacion de BFF. |
|  |  Implementacion Consulta de Propiedad por ID. |
| Haiber Humberto Galindo Sanchez  | Implementacion de Consulta de Contrato por ID de Compañia y ID de Propiedad. |
|  | Implmentacion de Rollback de Propiedad por ID. |
| Jorge M. Carrillo                | Implementacion de Consulta de Compañia por ID |
|  | Implementacion de Saga por Orquestacion |
| Shiomar Alberto Salazar Castillo | Implmentacion de Rollback de Compañia por ID | 
|  | Implementacion de Saga por Orquestacion |

> Por favor considerar que los usuarios de GitHub jhon.caicedo y stonejfg, corresponden al Compañero Jhon Fredy Guzmán Caicedo.

> Por favor considerar que los usuarios de GitHub haibergalindouniandes y CommitUser-at-407747150537, corresponden al Compañero Haiber Humberto Galindo. Sanchez


### Transaccion Larga Seleccionada
**Micro de Orquestacion hace creacion de Compañia, Propiedad para luego hacer la creacion de un nuevo Contrato y hace rollback en caso de error.**

#### Ejemplo de peticion al BFF Web:
**endpoint:** `/bff-propiedad` Metodo **POST**

```
{
    "ciudad": "Bogota",
    "direccion": "calle 125",
    "documento_identidad_numero_identificacion": "10189832943",
    "documento_identidad_tipo": "NIT",
    "email_contacto": "pepito@gmail.com",
    "estado_compania": "Registrado",
    "latitud": 4.60971,
    "longitud": -74.08175,
    "nombre_compania": "Starbucks 122",
    "pais": "Colombia",
    "representante_legal": "Pepito Peleaz",
    "telefono_contacto": "695587569",
    "tipo_industria": "Laboratorio",
    "nombre_propiedad": "Bodegas las Palmas",
    "tipo_propiedad": "Bodega",
    "departamento": "Cundinamarca",
    "codigo_postal": "110110",
    "area_lote": 500,
    "estrato_socioeconomico": 3,
    "valor_venta": 740000000.00,
    "valor_arriendo_mensual": 5500000.00,
    "moneda": "COL",
    "propietario": "Carlos Enrique Morales",
    "arrendatario": "Nestor Guillermo Salcedo",
    "estado": "Activo",
    "fecha_inicio": "2024-02-29",
    "fecha_fin": "2028-02-29",
    "fecha_ejecucion": "2024-02-20",
    "monto": 12500,
    "tipo": "Arrendamiento"
}
```

#### BFF Consulta de Contrato por Direccion:
**endpoint:** `bff-propiedad/direccion?direccion="calle 125"` Metodo **GET**

#### Diagrama de secuencia 
![Orquestacion_MISW4406](https://github.com/shiomar-salazar/MISW4406-202411-Entrega-3-4-5/assets/111320185/279e24ec-34bc-49ae-a905-ec0111b3d378)


### Despliegue en la Nube

#### Instancia de VM
![image](https://github.com/shiomar-salazar/MISW4406-202411-Entrega-3-4-5/assets/111320185/4314c6a7-9bc7-43db-9e7f-6a7450da8db1)

#### Configuracion de Red
![image](https://github.com/shiomar-salazar/MISW4406-202411-Entrega-3-4-5/assets/111320185/1c42be85-f289-4b82-85ed-481a1f729300)

#### Logs de Instancia
* Logs de Instancia de Servicios de Contratos
![image](https://github.com/shiomar-salazar/MISW4406-202411-Entrega-3-4-5/assets/111320185/64274d72-ce33-4721-aa51-d280351da0cc)

* Logs de Eventos de Pulsar

![image](https://github.com/shiomar-salazar/MISW4406-202411-Entrega-3-4-5/assets/111320185/a04be190-3bd2-4a25-93a0-f1cc0ff9c315)


#### Captura de SagaLog
* Sagalog de Proceso Exitoso

![image](https://github.com/shiomar-salazar/MISW4406-202411-Entrega-3-4-5/assets/111320185/18ef0b14-4f2a-4f22-8e8d-2ea022ab1b4e)

* Sagalog de Proceso de Compensacion

![image](https://github.com/shiomar-salazar/MISW4406-202411-Entrega-3-4-5/assets/111320185/4110f71e-2535-49b6-a252-0d40897aca60)

### Video Entrega 5
[Sharepoint con video de entrega](https://uniandes-my.sharepoint.com/:v:/g/personal/s_salazarc_uniandes_edu_co/ETjvgBfrB9pPvs6A-xKW5PEBu9JU1fnT_SzfDHCd8132vA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=ORoHLr)
