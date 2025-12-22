
---

## 🎮 Interacción en consola

Flujo básico de uso:[file:66]

1. El programa pregunta cuántos jugadores van a jugar (máximo 10).[file:66]  
2. Para cada jugador:
   - Se pide el nombre.  
   - Se solicita el dinero inicial del jugador.  
3. Para cada turno de cada jugador:
   - Se muestra cuánto dinero tiene y se pregunta cuánto quiere apostar.  
   - Se comprueba que la apuesta no supera el saldo del jugador ni la capacidad de pago de la banca.  
   - Se genera un número aleatorio de ruleta (0–35) con su color correspondiente.[file:64][file:66]  
   - Se muestra un menú de tipos de apuesta:

     ```
     A que quieres apostarle?

     ╭──────────────╮╭──────────────╮╭──────────────╮
     │ 1. Color      ││ 2. Numero    ││ 3. Par/impar │
     ╰──────────────╯╰──────────────╯╰──────────────╯
     ```

   - Según la opción elegida:
     - **Color**: Rojo (x2), Negro (x2) o Verde (x35).[file:66]  
     - **Número**: se introduce un número entre 0 y 35.[file:66]  
     - **Par/Impar**: se apuesta a que el número será par o impar.[file:66]  
   - Se calcula el resultado, se actualizan los saldos y se informa si el jugador ha ganado o perdido, mostrando el dinero actual.[file:63][file:66]  
   - Se pregunta si quiere seguir jugando (`1` = Sí, `2` = No).[file:66]

Casos especiales:[file:66]

- Si sale 0 y la apuesta no es correcta, la banca gana la apuesta.  
- Si la banca no puede pagar el premio correspondiente, entrega todo su dinero al jugador y el banco se “cierra”.  
- Si un jugador se queda sin dinero, se indica por consola y deja de jugar.

---

## 👤 Autor

Autor: **Guillermo García (Guigarmon3)**, estudiante de IES La Vereda (Valencia).  

Proyecto pensado para practicar lógica de juego, POO en Java y simulación de un sistema de apuestas de casino en consola.
