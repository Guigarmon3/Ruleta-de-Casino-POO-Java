# 🎰 Ruleta de Casino (POO en Java)

Juego de ruleta de casino por consola escrito en Java para practicar programación orientada a objetos: jugadores con su propio saldo, apuestas, banca y pagos según el tipo de apuesta.

## 🎮 Interacción en consola

Flujo básico de uso:

1. El programa pregunta cuántos jugadores van a jugar (máximo 10).  
2. Para cada jugador:
   - Se pide el nombre.  
   - Se solicita el dinero inicial del jugador.  
3. Para cada turno de cada jugador:
   - Se muestra cuánto dinero tiene y se pregunta cuánto quiere apostar.  
   - Se comprueba que la apuesta no supera el saldo del jugador ni la capacidad de pago de la banca.  
   - Se genera un número aleatorio de ruleta (0–35) con su color correspondiente.  
   - Se muestra un menú de tipos de apuesta:

     ```
     A que quieres apostarle?

     ╭──────────────╮╭──────────────╮╭──────────────╮
     │ 1. Color      ││ 2. Numero    ││ 3. Par/impar │
     ╰──────────────╯╰──────────────╯╰──────────────╯
     ```

   - Según la opción elegida:
     - **Color**: Rojo (x2), Negro (x2) o Verde (x35).  
     - **Número**: se introduce un número entre 0 y 35.  
     - **Par/Impar**: se apuesta a que el número será par o impar.  
   - Se calcula el resultado, se actualizan los saldos y se informa si el jugador ha ganado o perdido, mostrando el dinero actual.  
   - Se pregunta si quiere seguir jugando (`1` = Sí, `2` = No).

Casos especiales:

- Si sale 0 y la apuesta no es correcta, la banca gana la apuesta.  
- Si la banca no puede pagar el premio correspondiente, entrega todo su dinero al jugador y el banco se “cierra”.  
- Si un jugador se queda sin dinero, se indica por consola y deja de jugar.

---

## 👤 Autor

Autor: **Guillermo García (Guigarmon3)**, estudiante de IES La Vereda (Valencia).  
