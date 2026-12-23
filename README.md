# CI/CD de Genie Agents con Databricks Automation Bundles (DABs)

**Proyecto:** `genie_agents`  
**Alcance:** laboratorio personal con Databricks Free Edition  
**Ubicación local:** directorio `genie_agents` de tu equipo  
**Fecha de documentación:** 22 de diciembre de 2026

Este documento reúne las decisiones, conceptos y pasos utilizados para administrar un Genie Agent como código, adaptar sus referencias a Unity Catalog según el ambiente y desplegarlo en distintos workspaces mediante Databricks Automation Bundles (DABs). La implementación utiliza Python únicamente para el mutator de Genie y prepara el proyecto para una futura automatización mediante GitHub Actions.

## 1. Objetivo y resultado del laboratorio

Mantener una única definición de Genie en formato JSON y desplegarla en DEV, CERT y PROD sin duplicar el código fuente ni editar manualmente las referencias a las tablas para cada ambiente.

El Genie de referencia es **Bakehouse Media and Sales Insights Agent**, exportado con la clave de recurso `nombre_genie`. Utiliza seis tablas del conjunto de ejemplo `samples.bakehouse`.

Estado al cierre de esta sesión:

- Configuración local, dependencia del mutator y lookup del warehouse: preparados y verificados.
- Catálogos, esquemas y tablas de los tres ambientes: creados en los workspaces correspondientes, según la confirmación del usuario.
- Validación y primer despliegue en DEV: exitosos, según las pruebas reportadas.
- Despliegue en CERT en un segundo workspace: exitoso, según las pruebas reportadas.
- PROD: definido y validado durante la configuración; no se ha confirmado un despliegue en PROD.
- Eliminación de despliegues: se revisó el comando `bundle destroy`. No se registra como ejecutado porque no se recibió una salida específica que confirme qué target fue destruido.
- GitHub Actions: pendiente de implementación. No existe todavía un workflow validado ni una autenticación empresarial de CI/CD configurada.

## 2. Arquitectura del proyecto

```mermaid
flowchart TD
    A[Repositorio: una definición YAML y JSON] --> B[Databricks CLI / DABs]
    B --> C[Selecciona target y resuelve variables]
    C --> D[Lookup del SQL Warehouse por nombre]
    C --> E[Mutator Python: Genie Agent Retarget]
    D --> F[Configuración resultante del Genie]
    E --> F
    F --> G[DEV: Workspace 1]
    F --> H[CERT: Workspace 2]
    F --> I[PROD: Workspace 2]
```

| Target | Host | Catálogo | Esquema | Perfil local |
| --- | --- | --- | --- | --- |
| `dev` | `https://<DEV_WORKSPACE_HOST>` | `genie_dev` | `bakehouse_dev` | `GENIE_TEST` |
| `cert` | `https://<CERT_PROD_WORKSPACE_HOST>` | `genie_cert` | `bakehouse_cert` | `GENIE_CERT_PROD` |
| `prod` | `https://<CERT_PROD_WORKSPACE_HOST>` | `genie_prod` | `bakehouse_prod` | `GENIE_CERT_PROD` |

DEV y CERT/PROD tienen separación física por workspace. CERT y PROD comparten el segundo workspace de laboratorio, pero tienen separación lógica por catálogo, esquema, target y ruta de despliegue. En una empresa se debe adaptar esta topología a los workspaces, políticas de seguridad, datos y responsables reales de cada ambiente.

## 3. Herramientas, librerías y decisiones sobre el entorno Python

| Componente | Función | Decisión de este proyecto |
| --- | --- | --- |
| Databricks CLI | Valida, genera, planifica, despliega y elimina recursos de DABs; se autentica contra Databricks. | CLI `1.32.0`. |
| Python | Ejecuta el código del mutator en el equipo o runner de CI/CD. | Python `3.14.5`. |
| pip | Instala las dependencias declaradas en el proyecto. | pip `26.1.1`; uso de dependency groups. |
| venv | Aísla dependencias mediante un entorno virtual. | Opcional; no se usa en esta implementación. |
| uv | Gestiona entornos, dependencias y lockfiles. | Opcional; se evaluó y se decidió no utilizarlo. |
| databricks-bundles | Integra definiciones y transformaciones Python con DABs (PyDABs). | `1.32.0`, alineada con la CLI. |
| pydabs-genie-agent-retarget | Mutator externo que reescribe referencias de Unity Catalog en el JSON de Genie. | `0.1.2`. |
| Git | Control de versiones y posterior integración con GitHub. | Disponible localmente; workflow pendiente. |

### ¿Por qué no usamos uv ni venv?

Ni `uv` ni un entorno virtual son requisitos funcionales de PyDABs. La CLI necesita encontrar un intérprete de Python con las librerías disponibles. Para este laboratorio utilizamos pip y la instalación local de Python sin activar `.venv`. En un runner hospedado y temporal de GitHub Actions, instalar directamente las librerías también puede ser suficiente. En un runner persistente o en una computadora con múltiples proyectos, aislar dependencias con `venv` o `uv` sigue siendo una buena práctica.

No se versionan archivos de entornos virtuales, tokens, archivos `.env`, el caché/estado local `.databricks/`, la configuración local `.vscode/` ni los scripts SQL de preparación del laboratorio (`sql/`). El archivo `.gitignore` ya contempla estos elementos. Un entorno virtual no debe copiarse de una máquina a otra; se reconstruye a partir de las dependencias.

## 4. Estructura de archivos del proyecto

```text
genie_agents/
├── README.md
├── databricks.yml
├── pyproject.toml
├── .gitignore
├── resources/
│   └── nombre_genie.genie_space.yml
└── src/
    └── nombre_genie.geniespace.json
```

La estructura anterior muestra solamente los archivos versionados. La carpeta `sql/`, con `setup_dev.sql`, `setup_cert.sql` y `setup_prod.sql`, se conserva en el equipo local y está excluida mediante `.gitignore`; no se incluye en los clones del repositorio. Su finalidad fue preparar los datos de ejemplo una sola vez, no ejecutar tareas del CI/CD de Genie. La CLI o el editor también pueden generar `.databricks/` y `.vscode/`, ambas excluidas del control de versiones. La carpeta `.github/workflows/` se incorporará cuando se implemente la automatización.

## 5. Preparación e instalación

En Windows, asegúrate de que la **carpeta** que contiene `databricks.exe`, no el archivo `.exe` individual, esté registrada en el PATH. Es necesario abrir una nueva terminal si no se ha actualizado la sesión.

Desde PowerShell (sustituye `<RUTA_LOCAL_DEL_PROYECTO>` por tu ruta real):

```powershell
cd "<RUTA_LOCAL_DEL_PROYECTO>"
databricks version
python --version
python -m pip --version
```

El archivo `pyproject.toml` declara las dependencias de desarrollo (el código Python se utiliza durante la preparación y el despliegue del Bundle):

```toml
[project]
name = "genie-agent-dabs"
version = "0.1.0"
requires-python = ">=3.14"
dependencies = []

[dependency-groups]
dev = [
    "databricks-bundles==1.32.0",
    "pydabs-genie-agent-retarget==0.1.2",
]
```

Instalación y comprobación:

```powershell
python -m pip install --group dev
python -m pip show databricks-bundles pydabs-genie-agent-retarget
python -m pip check
python -c "from genie_agent_retarget import retarget_genie_spaces; print('Mutator OK')"
```

La opción `--group` requiere pip 25.1 o posterior. No se necesita `requirements.txt` duplicado ni `uv.lock`. Las versiones directas están fijadas; eso no implica un bloqueo completo de todas las posibles dependencias transitivas. Para una implementación empresarial se debe definir una estrategia de reproducibilidad y de actualización de versiones aprobada.

## 6. Autenticación en dos workspaces

Para las pruebas interactivas se utilizaron perfiles locales de Databricks CLI con OAuth. Cada perfil se asocia al host correcto. No se incluyen credenciales en el repositorio.

```powershell
# Workspace DEV (si se necesita crear o renovar el perfil)
databricks auth login --host "https://<DEV_WORKSPACE_HOST>" --profile GENIE_TEST

# Workspace CERT y PROD
databricks auth login --host "https://<CERT_PROD_WORKSPACE_HOST>" --profile GENIE_CERT_PROD

# Ver perfiles
databricks auth profiles
```

Los hosts reales y los perfiles no se incorporan en `databricks.yml`: se mantienen en la configuración local de autenticación y, posteriormente, como variables de cada GitHub Environment. En la CLI se selecciona explícitamente el perfil con `-p`. Reemplaza los marcadores de URL de los ejemplos por los hosts de tus workspaces al ejecutar `auth login`. Antes de cada despliegue o eliminación, comprueba que el host y el target mostrados por la validación correspondan al ambiente esperado; sin `host` fijo, seleccionar el perfil incorrecto puede apuntar a otro workspace. En GitHub Actions se proporcionará `DATABRICKS_HOST` desde el ambiente seleccionado, sin escribir el valor real en el repositorio.

Free Edition se utiliza aquí con fines personales de aprendizaje. Tiene limitaciones de administración, cómputo, autenticación y cuotas; la disponibilidad de una identidad no interactiva para una automatización empresarial debe comprobarse en el entorno real, no asumirse a partir del laboratorio.

## 7. Exportación de un Genie y configuración como código

Para listar los Genie Agents accesibles:

```powershell
databricks genie list-spaces -p GENIE_TEST
```

Para obtener la definición de uno existente, indicar su ID real y una clave de recurso estable:

```powershell
databricks bundle generate genie-space `
    --existing-id ID_DEL_GENIE `
    --key nombre_genie `
    -t dev `
    -p GENIE_TEST
```

Este comando genera el archivo YAML en `resources/` y la definición serializada `.geniespace.json` en `src/`. La generación, por sí sola, no vincula al Genie original con el estado del Bundle y no actualiza ni crea un Genie en Databricks.

El recurso quedó configurado en `resources/nombre_genie.genie_space.yml` con:

```yaml
resources:
  genie_spaces:
    nombre_genie:
      title: "Bakehouse Media and Sales Insights Agent"
      warehouse_id: ${var.warehouse_id}
      file_path: ../src/nombre_genie.geniespace.json
      parent_path: ${workspace.root_path}
```

El archivo real incluye además su descripción. La ruta `file_path` es relativa al archivo YAML que declara el recurso. El JSON contiene la configuración del agente: fuentes de datos, instrucciones, ejemplos SQL, joins, benchmarks y demás campos serializados. La descripción externa del recurso YAML no forma parte de las modificaciones internas del mutator.

Los recursos YAML se incorporan al Bundle mediante:

```yaml
include:
  - resources/*.yml
```

En este proyecto se eligió crear copias nuevas por ambiente y no adoptar el Genie original. Si se necesita adoptar un recurso preexistente, `bundle deployment bind` lo vincula a una clave del Bundle; se debe evitar gestionar un mismo recurso mediante varios despliegues independientes. No se realizó bind en esta implementación.

## 8. PyDABs y el mutator de Genie

### DABs declarativo y PyDABs

DABs describe los recursos, los ambientes y la configuración en YAML. PyDABs complementa ese modelo con Python, por ejemplo mediante resource loaders (creación de definiciones programáticas) y resource mutators (transformación de los recursos durante el procesamiento del Bundle).

El mutator se ejecuta durante los comandos del Bundle; no es una tarea del Genie o de un Job que se ejecute en un clúster. La integración se registra en `databricks.yml`:

```yaml
bundle:
  name: genie_agents
  engine: direct

python:
  mutators:
    - genie_agent_retarget:retarget_genie_spaces
```

No se declara `venv_path`, por lo que la CLI usa Python disponible en el entorno de ejecución. El motor directo soporta el recurso `genie_spaces`.

### ¿Qué transforma el mutator?

Las referencias a tablas se pueden escribir como `catalog.schema.table` dentro del JSON. La librería externa permite cambiar prefijos de catálogo, de esquema o nombres completos de tabla. También adapta las referencias compatibles en instrucciones, joins, expresiones y consultas SQL de ejemplo y benchmarks.

En este proyecto usamos **un mapeo de esquema**, que preserva el nombre de cada tabla:

```yaml
variables:
  catalog_name:
    description: Catalogo de Unity Catalog del ambiente destino.

  schema_name:
    description: Esquema de Unity Catalog del ambiente destino.

  genie_table_mapping:
    type: complex
    default:
      samples.bakehouse: ${var.catalog_name}.${var.schema_name}
```

Cuando se selecciona un target, DABs resuelve las variables correspondientes. El mutator utiliza el mapeo resultante sobre la definición del Genie.

| Original | DEV | CERT | PROD |
| --- | --- | --- | --- |
| `samples.bakehouse.sales_transactions` | `genie_dev.bakehouse_dev.sales_transactions` | `genie_cert.bakehouse_cert.sales_transactions` | `genie_prod.bakehouse_prod.sales_transactions` |

Se probó localmente el retargeting de las seis fuentes en los tres ambientes y se comprobó que el JSON original no se modificó. Un mapeo `default: {}` conserva los nombres originales. La regla más específica prevalece si existen varias reglas aplicables. Las tablas sin una referencia totalmente cualificada pueden requerir revisión manual, y no se garantiza la adaptación de fuentes distintas de las referencias de tabla soportadas por la versión instalada.

Prueba local opcional sin modificar el JSON de origen:

```powershell
python -X utf8 -m genie_agent_retarget src/nombre_genie.geniespace.json -m samples.bakehouse=genie_cert.bakehouse_cert
```

El resultado se escribe en la salida estándar. No utilizar `--in-place` si se desea preservar la definición original. Si se exporta posteriormente un Genie desplegado en CERT o PROD, habrá que cuidar que sus referencias no sustituyan accidentalmente las referencias de origen del repositorio.

## 9. Lookup del SQL Warehouse

Inicialmente se parametrizó un ID fijo de warehouse. Se sustituyó por una funcionalidad nativa de DABs: `lookup` busca un recurso existente por nombre y devuelve el ID correspondiente al workspace del target.

```yaml
variables:
  warehouse_id:
    description: ID del SQL Warehouse obtenido por nombre en el workspace destino.
    lookup:
      warehouse: Serverless Starter Warehouse
```

Con esto `${var.warehouse_id}` se resuelve en el recurso de Genie sin necesitar IDs hardcodeados. El warehouse tiene que existir, ser accesible por la identidad autenticada y tener un nombre inequívoco dentro de su workspace.

Si en la empresa los nombres difieren entre ambientes, se puede sobrescribir el lookup en cada target:

```yaml
targets:
  cert:
    variables:
      warehouse_id:
        lookup:
          warehouse: Warehouse CERT
```

Comandos de diagnóstico:

```powershell
databricks warehouses list -p GENIE_TEST
databricks warehouses list -p GENIE_CERT_PROD
```

El lookup del warehouse es nativo de DABs y no requiere el mutator de Python. El mutator se encarga de las referencias a Unity Catalog, que son una responsabilidad distinta.

## 10. Targets y organización de las rutas

La configuración real se encuentra en `databricks.yml`. DEV utiliza `mode: development` y una ruta predeterminada asociada al usuario que despliega. CERT y PROD utilizan `mode: production` y una ruta dedicada. Los hosts se resuelven mediante el perfil local elegido o la variable de autenticación `DATABRICKS_HOST` en CI/CD:

```yaml
targets:
  dev:
    default: true
    mode: development
    variables:
      catalog_name: genie_dev
      schema_name: bakehouse_dev

  cert:
    mode: production
    workspace:
      root_path: /Workspace/Deployments/${bundle.name}/${bundle.target}
    variables:
      catalog_name: genie_cert
      schema_name: bakehouse_cert

  prod:
    mode: production
    workspace:
      root_path: /Workspace/Deployments/${bundle.name}/${bundle.target}
    variables:
      catalog_name: genie_prod
      schema_name: bakehouse_prod
```

`workspace.root_path` es el espacio del Bundle para administrar su despliegue, archivos y estado. No es una ruta de Unity Catalog. `genie_spaces.parent_path` determina la carpeta donde se crea el Genie; en este laboratorio se relacionó con `${workspace.root_path}` para separar también los agentes por ambiente.

Rutas de CERT y PROD:

```text
/Workspace/Deployments/genie_agents/cert
/Workspace/Deployments/genie_agents/prod
```

Se decidió no depender de la carpeta personal del desarrollador en estos ambientes. La CLI había recomendado inicialmente fijar `root_path` para `mode: production`; una ruta fija evita que distintos usuarios desplieguen accidentalmente instancias separadas del mismo target. Para crear la carpeta principal cuando sea necesario:

```powershell
databricks workspace mkdirs /Workspace/Deployments/genie_agents -p GENIE_CERT_PROD
```

En una implementación real, esta carpeta debe estar bajo control del equipo, con permisos de escritura restringidos a las identidades de despliegue. No utilizar una ruta compartida abierta a todos los usuarios como ubicación de producción. La configuración de una ruta no crea por sí sola un modelo de seguridad. Se debe mantener estable `root_path` después del despliegue: cambiarlo sin gestionar el estado puede tener como consecuencia que DABs no encuentre la instancia anterior y cree recursos adicionales.

## 11. Preparación de Unity Catalog

El mutator no crea catálogos, esquemas, tablas ni mueve datos. Las fuentes requeridas tienen que existir en el target antes de desplegar Genie y deben ser compatibles con las consultas e instrucciones que se han definido.

Tablas de origen de `samples.bakehouse`:

1. `media_customer_reviews`
2. `media_gold_reviews_chunked`
3. `sales_customers`
4. `sales_franchises`
5. `sales_suppliers`
6. `sales_transactions`

Se prepararon tres scripts separados en `sql/` y se ejecutaron, según lo reportado, en sus workspaces correspondientes. Estos archivos son auxiliares locales, están ignorados por Git y no se publican en el repositorio. Si otro desarrollador necesita reproducir el laboratorio, puede utilizar el ejemplo de DDL de esta sección para preparar las seis tablas de origen; en la empresa, el aprovisionamiento de datos corresponde al equipo o pipeline responsable:

| Script | Workspace destino | Objetos |
| --- | --- | --- |
| `sql/setup_dev.sql` | Workspace 1 | `genie_dev.bakehouse_dev` |
| `sql/setup_cert.sql` | Workspace 2 | `genie_cert.bakehouse_cert` |
| `sql/setup_prod.sql` | Workspace 2 | `genie_prod.bakehouse_prod` |

Ejemplo de creación de datos de laboratorio (fragmento de DEV):

```sql
SHOW TABLES IN samples.bakehouse;
CREATE CATALOG IF NOT EXISTS genie_dev;
CREATE SCHEMA IF NOT EXISTS genie_dev.bakehouse_dev;

CREATE TABLE IF NOT EXISTS genie_dev.bakehouse_dev.sales_transactions
USING DELTA
AS SELECT * FROM samples.bakehouse.sales_transactions;

SHOW TABLES IN genie_dev.bakehouse_dev;
```

Los scripts hacen copias físicas de datos de ejemplo mediante CTAS (`CREATE TABLE AS SELECT`), sin sobrescribir objetos existentes. Esto consume recursos y almacenamiento de Free Edition; es una preparación del laboratorio, no un modelo de promoción o copia de datos productivos. Los permisos, descripciones, propiedades y otros metadatos de la tabla de origen no necesariamente se reproducen mediante CTAS. En un proyecto real, los objetos de datos los prepara el pipeline responsable y se verifica el contrato compatible que requiere Genie.

## 12. Validación, plan y despliegue manual

Ejecutar todos los comandos desde el directorio que contiene `databricks.yml`.

### DEV

```powershell
databricks bundle validate -t dev -p GENIE_TEST
databricks bundle plan -t dev -p GENIE_TEST
databricks bundle deploy -t dev -p GENIE_TEST
databricks bundle summary -t dev -p GENIE_TEST
```

### CERT

```powershell
databricks bundle validate -t cert -p GENIE_CERT_PROD
databricks bundle plan -t cert -p GENIE_CERT_PROD
databricks bundle deploy -t cert -p GENIE_CERT_PROD
databricks bundle summary -t cert -p GENIE_CERT_PROD
```

### PROD (solo cuando se apruebe la promoción)

```powershell
databricks bundle validate -t prod -p GENIE_CERT_PROD
databricks bundle plan -t prod -p GENIE_CERT_PROD
databricks bundle deploy -t prod -p GENIE_CERT_PROD
databricks bundle summary -t prod -p GENIE_CERT_PROD
```

| Comando | Propósito |
| --- | --- |
| `validate` | Valida la configuración y la resolución de variables, recursos y autenticación. No garantiza por sí solo que una conversación con Genie sea correcta. |
| `plan` | Previsualiza las creaciones, modificaciones y eliminaciones previstas, sin ejecutar el despliegue. |
| `deploy` | Aplica los cambios al target seleccionado. |
| `summary` | Muestra información y recursos del Bundle y permite identificar el recurso asociado al despliegue. |

En el primer plan de DEV se obtuvo:

```text
create genie_spaces.nombre_genie

Plan: 1 to add, 0 to change, 0 to delete, 0 unchanged
```

Ese resultado indica la creación de un recurso nuevo. Si un plan muestra actualizaciones o eliminaciones no previstas, detenerse y revisar antes de ejecutar `deploy`.

### Comprobaciones posteriores

- El nuevo Genie existe en el workspace y carpeta esperados.
- Su warehouse corresponde al nombre resuelto en ese target, no a un ID copiado de otro workspace.
- Las seis tablas apuntan al catálogo y esquema correspondientes al target.
- Las referencias SQL en consultas de ejemplo y benchmarks son coherentes con ese ambiente.
- Realizar preguntas de prueba y comprobar resultados de negocio, permisos y tiempos de respuesta. La promoción de PROD debería depender de las pruebas de CERT y de una aprobación.

Para inspeccionar el contenido de un Genie concreto sin volver a exportar su definición sobre el repositorio:

```powershell
databricks genie get-space ID_DEL_GENIE --include-serialized-space -p GENIE_CERT_PROD -o json
```

El ID de Genie se asigna por recurso desplegado y puede diferir entre ambientes. El JSON de origen debe mantenerse independiente de los resultados de cada despliegue.

## 13. Eliminar un despliegue (destroy)

`bundle destroy` elimina los recursos y artefactos administrados por el despliegue del target seleccionado. Es una operación destructiva: comprobar el target, perfil y recursos antes de confirmar.

Ejemplo para eliminar CERT sin afectar DEV:

```powershell
databricks bundle summary -t cert -p GENIE_CERT_PROD
databricks bundle destroy -t cert -p GENIE_CERT_PROD
```

Otros ambientes, si estuvieran desplegados:

```powershell
databricks bundle destroy -t dev -p GENIE_TEST
databricks bundle destroy -t prod -p GENIE_CERT_PROD
```

Mantener la confirmación interactiva durante las pruebas. `--auto-approve` omite esas confirmaciones y no es apropiado para una eliminación accidental o no revisada. El recurso eliminado se puede recrear mediante `deploy`, pero será una creación de recurso y no una recuperación de su estado anterior.

Los catálogos, esquemas y tablas preparados manualmente con SQL no están definidos como recursos de este Bundle, por lo que su eliminación no se realiza con `bundle destroy`. Tampoco deben borrarse los archivos locales YAML/JSON para destruir el despliegue. Si lo que se busca es mantener un recurso remoto pero dejar de gestionarlo con el Bundle, se trata de una desvinculación, no de un `destroy`.

## 14. Troubleshooting y aprendizajes

| Síntoma | Revisión recomendada |
| --- | --- |
| CLI no encontrada en PowerShell | Comprobar PATH y reiniciar la terminal; verificar `databricks version`. |
| Error al importar el mutator | Confirmar el Python activo, `python -m pip show ...` y las versiones declaradas en `pyproject.toml`. |
| La CLI y `databricks-bundles` tienen versiones diferentes | Alinear versiones y volver a instalar las dependencias. |
| `lookup` no encuentra el warehouse | Confirmar el perfil y el nombre exacto en `databricks warehouses list`; usar un nombre inequívoco por workspace. |
| Recomendación sobre `root_path` en producción | Configurar una ruta explícita, estable, dedicada y con los permisos adecuados. |
| No existe una tabla después del retargeting | Crear o validar los objetos de datos en el workspace y target correctos; comprobar la compatibilidad de columnas. |
| El Genie usa las tablas del ambiente incorrecto | Revisar el target elegido, el mapa `genie_table_mapping` y las referencias originales del JSON. |
| `plan` propone crear una segunda instancia cuando se esperaba actualizar | Revisar nombre del Bundle, target, workspace, root path, clave del recurso y estado del despliegue. No desplegar hasta comprender la diferencia. |
| Aparecen recomendaciones, warnings o errores de validación | Diferenciarlos: una recomendación no necesariamente bloquea la validación; un error debe corregirse. |

## 15. Próxima fase: CI/CD con GitHub Actions

La arquitectura de esta sesión está preparada para automatizarse, pero todavía falta implementar y probar el workflow. La siguiente fase debería incluir:

1. Versionar `databricks.yml`, `pyproject.toml`, los archivos YAML/JSON de Genie y esta documentación en Git. Mantener los scripts SQL de preparación del laboratorio fuera del repositorio; el CI/CD de Genie consume las fuentes de datos ya preparadas.
2. Crear `.github/workflows/` y definir una versión reproducible de Python y de Databricks CLI; instalar las dependencias con `python -m pip install --group dev`.
3. Configurar autenticación no interactiva aprobada por la organización, preferiblemente mediante una identidad de servicio con OAuth o federación según las políticas disponibles. No guardar tokens ni secretos en YAML ni reutilizar archivos de credenciales personales del laboratorio.
4. Definir los GitHub Environments y sus aprobaciones para DEV, CERT y PROD; usar permisos mínimos y rutas dedicadas por ambiente.
5. Automatizar `bundle validate`, luego `bundle plan` y la revisión de los cambios antes de `bundle deploy`. Conservar evidencia de los resultados y del commit desplegado.
6. Implementar pruebas funcionales y benchmarks de Genie en CERT. Separar la promoción del agente de la preparación del dato.
7. Establecer procedimiento de rollback, gestión del estado, auditoría y aprobación de operaciones destructivas; no automatizar `destroy` como paso ordinario del despliegue.

Para un laboratorio Free Edition, validar qué métodos de autenticación desatendida son realmente compatibles; la sesión actual solo confirma el flujo manual con CLI y perfiles interactivos. La arquitectura empresarial final debe usar las políticas de seguridad y los recursos de la organización. Los hosts del laboratorio no se incluyen en este repositorio; se configuran externamente por ambiente.

## 16. Referencias

- Databricks — [Configuración de Bundles en Python](https://docs.databricks.com/aws/en/dev-tools/bundles/python/).
- Databricks — [Variables, sustituciones y lookup de recursos](https://docs.databricks.com/aws/en/dev-tools/bundles/variables).
- Databricks — [Referencia de configuración de Bundles](https://docs.databricks.com/aws/en/dev-tools/bundles/reference).
- Databricks — [Preguntas frecuentes y buenas prácticas de despliegue](https://docs.databricks.com/aws/en/dev-tools/bundles/faqs).
- Databricks — [Motor de despliegue directo](https://docs.databricks.com/aws/en/dev-tools/bundles/direct).
- Databricks — [Comandos de Bundles](https://docs.databricks.com/aws/en/dev-tools/cli/bundle-commands).
- Databricks — [Autenticación de la CLI](https://docs.databricks.com/aws/en/dev-tools/cli/authentication).
- Databricks — [Limitaciones de Free Edition](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations).
- Alex Ott — [pydabs-genie-agent-retarget 0.1.2 en PyPI](https://pypi.org/project/pydabs-genie-agent-retarget/0.1.2/).
- pip — [Dependency Groups](https://pip.pypa.io/en/stable/user_guide/#dependency-groups).
