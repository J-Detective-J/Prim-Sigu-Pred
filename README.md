# Prim-Sigu-Pred
Este código calcula los conjuntos de primeros, siguientes y predicción

## Requisitos previos
- Python 3.8 o superior
Solo requiere la librería externa (collections)

## Para la ejecucion
Simplemente escribir en la consola `python` seguido de `gramatica.py`, la gramatica fue la dada en los ejercicios y puedes pasar de un txt a otro modificando `archivo` en el main (archivo modificable para pruebas).<br>
<img width="331" height="53" alt="image" src="https://github.com/user-attachments/assets/e70f12f3-97f1-4362-8727-238e3d5a9e98" />


------------------------------------------------------------------------------------------------------------------------------------------------------------
# Documentacion codigo

## 1. Lectura de la gramática
leer_gramatica()
Lee el archivo `.txt`
- Divide cada línea en lado izquierdo y derecho

- Construye un diccionario:
`{NoTerminal: [producciones]}`

## 2. Identificación de símbolos
`obtener_simbolos()`
Separa:
- No terminales (lado izquierdo)
- Terminales (símbolos restantes)

## 3. Cálculo de primeros
`calcular_first()`
Aplica reglas:
- Si inicia con terminal -> se agrega
- Si inicia con no terminal -> se agregan sus primeros
- Maneja epsilon (ε)
E itera hasta que no haya cambios

## 4. Cálculo de siguentes
`calcular_follow()`
Reglas:
- $ al símbolo inicial
- Se agregan `primeros` de los símbolos siguientes
- Si hay epsilon -> se agrega `siguiente` del padre
E Itera hasta converger

## 5. FIRST de una producción
`first_de_produccion()`
Calcula `primero` específico para una producción

## 6. Cálculo de predecir
`calcular_predict()`<br>
Si produccion NO tiene ε:<br>
-` prediccion = primero(producción)`<br>
Si contiene ε:<br>
-` prediccion = primero - {ε} ∪ siguiente`
