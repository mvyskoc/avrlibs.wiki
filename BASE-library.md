# BASE - basic functions
Copy all files from  `BASE` directory into your AVR project directory and modify `global.h` file. 

## AVRIO -input/output library
General way for work with the digital IO pins. Every pin is represented by 8-bit unsigned constant value. Names of these constants  are: `ioPB0`, `ioPD0`, `ioPD1`, etc. . You don't need (but still can) work directly with io port registers. You use function `digitalWrite(pin, value)` or `digitalRead(pin)` for write value to or read value from digital pin.
 
There are two kind of functions in the library:

 1. Static (macro) functions written by capital letters (PINMODE, DIGITAL_WRITE, DIGITAL_READ), where all input parameters must be constants - known at compile time.

 2. Dynamic functions written by lower case (pinMode, digitalWrite, digitalRead) which are more versatile but much more compute demanding. These functions are simillar to Arduino functions, but they don't do any verification which Arduion does (checking existence and type of the pin TIMER, PWM, handle interrupts, ...)

**Example:**
Write HIGH value to pins PB0, PD0, PD1, PD2.
```c
uint8_t pin = ioPD1;
uint8_t h_value = 1;

DIGITAL_WRITE(ioPB0, HIGH);
digitalWrite(ioPD0, HIGH);    //dynamic function
digitalWrite(pin, HIGH);      //dynamic function 
DIGITAL_WRITE(pin, HIGH);     //ERROR - cannot use macro function. Pin is not constant. 
DIGITAL_WRITE(ioPD2, value);  //OK - value can be variable. 
```
### The performance and the benefits:
`DIGITAL_WRITE` macro is very sophisticated function. You can set up to 8 IO pins in one command. In this case, the pins belonging to one register port are set or clear in one bit-mask manipulation.
If you setup only one pin for example with DIGITAL_WRITE(ioPB0, HIGH);. The macro is expanded to assembler instruction sbi, cbi. (If the memory address of port register is higher than 0x0F than the bit-mask manipulation is automatically used.)

**Example of macro expanding:**
DIGITAL_WRITE(ioPB0, ioPB1, ioPB7, ioPD0, ioPD3, ioPC1, HIGH)
```c
PORTB |= ((1 << 0) | (1 << 1) | (1 << 7);
PORTD |= (1 << 0) | (1 << 3);
sbi(PORTC, 1);  //Inline assembler function
```
Other benefit is simplicity and better readability of the code. Look at the LCD library. In the header file `lcd.h` are defined names for IO pins which the library use .

**Example:**
The header file include: 
```c
#define LCD_PIN_RS ioPB1
#define LCD_PIN_RW ioPB2        

/* 4-bit bus */
#define LCD_PIN_D4 ioPC2
#define LCD_PIN_D5 ioPC3
#define LCD_PIN_D6 ioPC4
#define LCD_PIN_D7 ioPC5
...
```
Somewhere in `lcd.c`:
```c
DIGITAL_WRITE(LCD_PIN_D0, LCD_PIN_D1, LCD_PIN_D2, LCD_PIN_D3,
              LCD_PIN_D4, LCD_PIN_D5, LCD_PIN_D6, LCD_PIN_D7,
              LOW);

PINMODE(LCD_PIN_D0, LCD_PIN_D1, LCD_PIN_D2, LCD_PIN_D3,
        LCD_PIN_D4, LCD_PIN_D5, LCD_PIN_D6, LCD_PIN_D7,
        INPUT);
```

### What are the pins ioPB0, ioPB1, ...
They are unsigned 8-bit constant value defined in avr_pins.h. You can work with them as with common numbers assign them into the variable or define new constant.

Pin numbers are in format PPPPPBBB, where:

 * PPPPP is port number - 0 = PORTA, 1 = PORTB, ... There are constants ioPORTA, ioPORTB, ... ioPORTL (maximum for AVR 8-bit microcontrollers)
 * BBB is bit number - number 0 - 7



