# helloworld_gha

## Descripción

Este repositorio es un primer acercamiento a **GitHub Actions**, diseñado para aprender los conceptos básicos de CI/CD (Integración y Despliegue Continuo) en GitHub.

Contiene un workflow simple que se ejecuta automáticamente cuando se realizan cambios en el repositorio, permitiendo entender cómo funcionan los pipelines automatizados.

## ¿Qué es GitHub Actions?

GitHub Actions es una plataforma de automatización que permite ejecutar flujos de trabajo (workflows) directamente en tu repositorio de GitHub. Estos workflows pueden compilar código, ejecutar pruebas, desplegar aplicaciones y mucho más.

## Estructura del Proyecto

```
helloworld_gha/
└── .github/
    └── workflows/
        └── ci.yml    # Archivo de configuración del workflow
```

## Workflow: hello-world-cloudcamp

### Eventos Disparadores

El workflow se ejecuta automáticamente cuando:

- **Push** a las ramas:
  - `main` (rama principal)
  - `feature/*` (cualquier rama que comience con "feature/")

- **Pull Request** hacia:
  - `main` (rama principal)

### Pasos del Workflow

El workflow ejecuta un job llamado **Hello World Job** que consta de 3 pasos:

#### 1. Checkout
```yaml
- name: Checkout
  uses: actions/checkout@v6
```
**¿Qué hace?** Clona el código del repositorio en la máquina virtual donde se ejecuta el workflow. Sin este paso, el runner estaría vacío.

#### 2. Hello World Action
```yaml
- name: Hello World Action
  run: echo "Hello, World!"
```
**¿Qué hace?** Ejecuta un comando simple que imprime "Hello, World!" en la consola. Es el clásico primer programa para verificar que todo funciona.

#### 3. List Files
```yaml
- name: list files
  run: ls -la
```
**¿Qué hace?** Lista todos los archivos y carpetas del repositorio con detalles (permisos, tamaño, fecha). Permite verificar que el código se clonó correctamente.

## Cómo Usar Este Proyecto

1. **Clona el repositorio:**
   ```bash
   git clone <url-del-repositorio>
   cd helloworld_gha
   ```

2. **Haz un cambio y súbelo:**
   ```bash
   git add .
   git commit -m "Mi primer commit"
   git push origin main
   ```

3. **Observa el workflow en acción:**
   - Ve a la pestaña **Actions** en GitHub
   - Verás el workflow ejecutándose
   - Haz clic en él para ver los logs de cada paso

## Conceptos Aprendidos

- ✅ Configuración básica de un workflow de GitHub Actions
- ✅ Eventos disparadores (push, pull_request)
- ✅ Definición de jobs y steps
- ✅ Uso de acciones predefinidas (actions/checkout)
- ✅ Ejecución de comandos shell en el runner
- ✅ Visualización de logs y resultados

## Próximos Pasos

Una vez dominado este ejemplo básico, puedes:

- Agregar pruebas automatizadas
- Compilar y construir aplicaciones
- Desplegar a servicios en la nube
- Integrar herramientas de análisis de código
- Crear workflows más complejos con múltiples jobs

---

**Nota:** Este es un proyecto educativo para aprender GitHub Actions. ¡Experimenta y diviértete automatizando! 🚀