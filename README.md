# EntradaySalida
;Practica Entrada-Salida
;PIC16F887, Cristal: 4MHz
;Luis Javier Hdez Bta

#include <xc.inc>

    ORG 0x00
    GOTO MAIN

PSECT code, class=CODE, delta=2

MAIN:
    
    CLRF ANSEL
    CLRF ANSELH

    
    MOVLW 0x01
    MOVWF TRISB

    CLRF PORTB

LOOP:
    BTFSC PORTB, 0    ; ¿Botón presionado? (RB0 = 1)
    BSF PORTB, 1      ; Enciende LED en RB1
    BTFSS PORTB, 0    ; ¿Botón no presionado?
    BCF PORTB, 1      ; Apaga LED en RB1
    GOTO LOOP

    END
