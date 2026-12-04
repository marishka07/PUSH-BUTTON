Push Button Controlled LED Using STM32 Microcontroller

## Aim
To interface a push button and an LED with an STM32 microcontroller and control the LED based on the status of the push button.
## Apparatus Required
| S. No. | Component | Quantity |
|---:|---|---:|
| 1 | STM32 development board | 1 |
| 2 | Push button | 1 |
| 3 | LED | 1 |
| 4 | 220–330 Ω resistor | 1 |
| 5 | Breadboard | 1 |
| 6 | Jumper wires | As required |
| 7 | USB cable | 1 |
## Pin Configuration
| Component | STM32 Pin | GPIO Mode |
|---|---|---|
| Push button | PA0 | GPIO Input – Pull-down |
| LED | PB3 | GPIO Output – Push-pull |
## Circuit Connections
- Connect one terminal of the push button to 3.3 V and the other terminal to PA0.
- Connect PB3 to the LED anode through a 220–330 Ω resistor.
- Connect the LED cathode to GND.
- Configure PA0 with an internal pull-down resistor.
## Algorithm
1. Start the program.
2. Initialize the STM32 microcontroller and system clock.
3. Configure PA0 as a GPIO input pin with pull-down.
4. Configure PB3 as a GPIO output pin.
5. Read the status of the push button.
6. If the push button is pressed, turn ON the LED.
7. Otherwise, turn OFF the LED.
8. Repeat steps 5–7 continuously.
## Program – Embedded C

~~~
while (1)
{
    /* USER CODE END WHILE */
	  if (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == GPIO_PIN_RESET)
	      {
	          HAL_Delay(30);

	          if (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == GPIO_PIN_RESET)
	          {
	              HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);

	              while (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == GPIO_PIN_RESET)
	              {
	              }

	              HAL_Delay(30);
	          }

}
 ~~~
## Output
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/2df57e06-a24d-48f7-948d-c98255320656" />



## Result
Thus, a push button was successfully interfaced with the STM32 microcontroller, and the LED was controlled based on the status of the push button.
