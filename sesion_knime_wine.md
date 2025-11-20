### **Objetivo de la Sesión**
Construir un flujo de trabajo (workflow) de Ciencia de Datos "End-to-End": desde la carga de un dato crudo desde internet hasta la evaluación de un modelo de predicción, pasando por la limpieza y transformación.

### **El Dataset Elegido: "Wine Quality (Red)"**
*   **Fuente:** UCI Machine Learning Repository.
*   **Por qué este y no otro:** Es un dataset real (propiedades físico-químicas del vino), es numérico (fácil de tratar), tiene un "target" claro (la calidad del vino) y, lo más importante, **requiere configurar el delimitador CSV**, lo cual es una lección vital para principiantes que el dataset Iris no enseña.
*   **URL del dato:** `https://archive.ics.uci.edu/ml/machine-learning-databases/wine-quality/winequality-red.csv`

---

### **Fase 0: Preparación del Entorno (5 min)**

1.  **Abrir KNIME:** Asegúrate de estar en la interfaz moderna (Modern UI). Verás un botón "Create New Workflow".
2.  **Nuevo Flujo:**
    *   Haz clic en **"Create New Workflow"**.
    *   Nómbrelo: `Tutorial_Wine_Quality_ML`.
    *   *Justificación:* El espacio de trabajo (canvas) es donde ocurre la magia. A la izquierda (o en el buscador superior) tienes el repositorio de nodos (herramientas) y en el centro tu mesa de trabajo.

---

### **Fase 1: Ingesta de Datos (15 min)**
*El objetivo es traer el dato desde internet a nuestro entorno local.*

#### **Nodo 1: CSV Reader**
Este es el nodo estándar para leer ficheros de texto planos.
1.  **Buscar el nodo:** En la barra de búsqueda (arriba a la izquierda o botón "Nodes"), escribe `CSV Reader`. Arrastra el nodo al canvas.
2.  **Configuración:**
    *   Haz doble clic en el nodo (o clic derecho -> Configure).
    *   **Settings / Input Location:** Selecciona "Custom/KNIME URL".
    *   Pega la URL: `https://archive.ics.uci.edu/ml/machine-learning-databases/wine-quality/winequality-red.csv`
    *   **IMPORTANTE - Pestaña "Format" (o sección inferior):** Verás que la "Preview" se ve rara (todo en una columna).
    *   Cambia el **Column Delimiter** de coma (`,`) a punto y coma (`;`).
    *   Activa la casilla **"Has Row Header"** si está desactivada (normalmente la primera fila son los nombres, KNIME lo suele detectar, pero verifica que "fixed acidity", etc., sean las cabeceras).

    >SI SALE EL ERROR: "No file system connected" in KNIME's CSV Reader node occurs when the node has an input file system connection port (the blue square on the left side) that isn't connected to any connector node.​

    >Solution
    Remove the input file system connection port from the CSV Reader node:​​

    >1 Right-click on the CSV Reader node

    >2 Select "Remove Input Port" or click on the blue square port icon

    >3 Once the port is removed, you'll be able to open the node's configuration dialog



3.  **Ejecutar:** Clic derecho -> **Execute**.
4.  **Verificar:** Pasa el ratón por encima del nodo ejecutado (verde) y haz clic en el icono de lupa/tabla que aparece flotando (Output Table).
    *   *Justificación:* Nunca asumas que el dato cargó bien. Siempre inspecciona las primeras filas. Debes ver columnas separadas como "alcohol", "pH", "quality".

---

### **Fase 2: Exploración (EDA) (20 min)**
*Antes de modelar, necesitamos entender qué tenemos entre manos.*

#### **Nodo 2: Statistics**
1.  **Conexión:** Busca `Statistics` y arrástralo. Conecta la salida del `CSV Reader` a la entrada del `Statistics`.
2.  **Configuración:** Por defecto analiza todas las columnas numéricas. Haz clic en OK/Execute.
3.  **Visualización:** Clic derecho -> **Open Statistics View**.
4.  **Análisis:**
    *   Fíjate en la columna **"quality"**. Mira el histograma.
    *   Verás que la mayoría de vinos son de calidad 5 o 6. Hay muy pocos de 3 o de 8.
    *   *Justificación:* Esto nos dice que predecir el número exacto (3, 4, 5...) será difícil porque hay pocas muestras de los extremos. Esto justifica la decisión que tomaremos en la siguiente fase.

---

### **Fase 3: Transformación y Limpieza (30 min)**
*Aquí convertiremos el problema en algo que podamos resolver más fácilmente: ¿Es el vino "Bueno" o "Regular"?*

#### **Nodo 3: Rule Engine (El motor de reglas)**
Vamos a crear una nueva columna llamada `wine_class`. Si la calidad es > 6, diremos "Good", si no, "Regular".
1.  **Conectar:** Del nodo `Statistics` (o directamente del `CSV Reader` si prefieres ramificar) al `Rule Engine`.
2.  **Configuración:**
    *   Doble clic para abrir.
    *   En el editor de expresiones escribe:
        ```text
        $quality$ > 6 => "Good"
        TRUE => "Regular"
        ```
        *(Nota: Puedes hacer doble clic en la columna "quality" de la lista izquierda para que se escriba sola).*
    *   **Append Column:** Abajo, selecciona "Append Column" y nómbrala: `class`.
3.  **Ejecutar:** Clic derecho -> Execute.
    *   *Justificación:* Los algoritmos de clasificación funcionan mejor (para principiantes) con clases binarias equilibradas que con regresiones de números enteros.

#### **Nodo 4: Column Filter**
Ya no necesitamos la columna numérica original `quality`, pues tenemos `class`.
1.  **Conectar:** Del `Rule Engine` al `Column Filter`.
2.  **Configuración:**
    *   Mueve `quality` al cuadro de la izquierda (**Exclude**).
    *   Deja todo lo demás (químicos y la nueva `class`) a la derecha (**Include**).
3.  **Ejecutar.**

#### **Nodo 5: Color Manager (Opcional pero recomendado)**
Para que los gráficos se vean bien.
1.  **Conectar:** Del `Column Filter` al `Color Manager`.
2.  **Configuración:** Selecciona la columna `class`. Asigna Verde a "Good" y Rojo/Gris a "Regular".
3.  **Ejecutar.**

#### **Nodo 6: Partitioning (Crucial)**
Debemos separar datos para enseñar al modelo (Train) y datos para examinarlo (Test).
1.  **Conectar:** Del `Color Manager` al `Partitioning`.
2.  **Configuración:**
    *   **Relative:** 80% (para entrenar).
    *   **Sampling:** Selecciona **"Stratified sampling"** y elige la columna `class`.
    *   *Justificación:* El muestreo estratificado asegura que si tenemos pocos vinos "Good", el 80% de esos pocos vayan al entrenamiento y el 20% al test, manteniendo la proporción. Si lo hacemos aleatorio puro, podríamos quedarnos sin vinos buenos en el test.

---

### **Fase 4: Modelado (Machine Learning) (20 min)**
*Usaremos un Árbol de Decisión. Es fácil de interpretar visualmente.*

#### **Nodo 7: Decision Tree Learner**
Este nodo "aprende" las reglas.
1.  **Conectar:** Conecta la **salida de arriba** (First Partition / Train) del nodo `Partitioning` a la entrada del `Decision Tree Learner`.
2.  **Configuración:**
    *   **Class Column:** Asegúrate de seleccionar `class`.
    *   **Quality Measure:** Gini Index (estándar).
    *   **Pruning:** Déjalo en MDL por defecto (ayuda a que el árbol no sea gigantesco).
3.  **Ejecutar.**
4.  **Visualización:** Clic derecho -> **Decision Tree View**.
    *   *Actividad:* Explora el árbol. ¿Cuál es la variable más importante (la que está arriba del todo)? Probablemente sea el "Alcohol" o la "Acidez". Esto ya es un insight valioso para el negocio.

---

### **Fase 5: Predicción y Evaluación (20 min)**
*Vamos a ver qué tal funciona nuestro modelo con datos que nunca ha visto.*

#### **Nodo 8: Decision Tree Predictor**
1.  **Conectar (Doble entrada):**
    *   Entrada **Verde (Modelo):** Conecta la salida del `Decision Tree Learner`.
    *   Entrada **Negra (Datos):** Conecta la **salida de abajo** (Second Partition / Test) del nodo `Partitioning`.
2.  **Configuración:**
    *   Normalmente no hay que tocar nada. Verifica que "Change prediction column name" esté marcado (creará una columna `Prediction (class)`).
3.  **Ejecutar.**

#### **Nodo 9: Scorer**
Nos dará la matriz de confusión y la precisión (Accuracy).
1.  **Conectar:** Salida del `Predictor` al `Scorer`.
2.  **Configuración:**
    *   **First Column:** `class` (la verdad real).
    *   **Second Column:** `Prediction (class)` (lo que dijo el modelo).
3.  **Ejecutar y Visualizar:**
    *   Clic derecho -> **View: Confusion Matrix**.
    *   *Interpretación:*
        *   **Accuracy:** ¿Qué porcentaje acertamos? (Probablemente ronde el 85-90% en este dataset simplificado).
        *   **Matriz:** Fíjate en los falsos positivos (vinos regulares que dijimos que eran buenos) y falsos negativos.

---

### **Fase 6: Visualización Final (10 min)**
*Vamos a ver gráficamente dónde acertamos.*

#### **Nodo 10: Scatter Plot (Plotly o Local)**
1.  **Conectar:** Conecta el `Decision Tree Predictor` al `Scatter Plot`.
2.  **Configuración:**
    *   X-Axis: `alcohol`
    *   Y-Axis: `sulphates` (o cualquier otro químico).
    *   Color: `class` (verás los colores que definimos antes).
    *   Shape (Forma): `Prediction (class)` (así verás círculos para una cosa y triángulos para otra, o simplemente visualiza si los puntos rojos y verdes se separan bien).

---

### **Resumen del Flujo (Para comprobación final)**
Tu flujo debería verse como una tubería que va de izquierda a derecha:
`CSV Reader` -> `Statistics` -> `Rule Engine` -> `Col Filter` -> `Color Mgr` -> `Partitioning`.
De `Partitioning` salen dos ramas:
1.  (Arriba) -> `DT Learner` -> (se une al Predictor).
2.  (Abajo) -> `DT Predictor` -> `Scorer`.

### **Cosicas:**
*   **El "Semáforo":** Explica constantemente el concepto del semáforo de los nodos (Rojo: No configurado, Amarillo: Listo, Verde: Ejecutado).
*   **La limpieza es clave:** Dedica tiempo a explicar por qué cambiamos el delimitador en el CSV Reader. Es el error nº1 en la vida real.
*   **Modern UI vs Classic:** Si no encuentras una opción en la versión 5.3, recuerda que se puede usar la barra de búsqueda dentro del cuadro de configuración.
