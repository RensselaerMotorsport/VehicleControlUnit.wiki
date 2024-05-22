First of all I wold like to clarify these notes are going to be unorganized as they are my notes of the process of getting the board to work. This document will be organized later to have clarity on the decisions made.

# Configuring the clock.
The default clock configuration settings were chose because as it is an advanced control timer.  
TIM1 was chose for the scheduler.
* changed the clock source to Internal Clock
* Changed the counter settings
    * Prescaler set to 47999, because the system clock is 48MHz, setting the prescaler to 47999 will divide the clock by 48000, resulting in a 1kHz timer clock (48MHz / 48000 = 1kHz).
    * Counter period set to 999, For a 1ms interval, set the ARR to 999 (1kHz clock / 1000 = 1ms).
