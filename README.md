# projeto-final-embarcatech
Projeto final do embarcatech 
#include <stdio.h>
#include <LiquidCrystal_I2C.h>
#include "pico/stdlib.h"
#include "hardware/pwm.h" 


#define SENSOR_PECA 15
#define BOTAO_DEFEITO 14
#define BUZZER_ALERTA 13
#define SERVO_PIN 16 


const uint TOP = 20000; 
const float DIVIDER = 125.0f;


void set_servo_angle(uint gpio, int angle) {
    
    uint level = 500 + (angle * 2000 / 180);
    pwm_set_gpio_level(gpio, level);
}


LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup() {

    lcd.init();
    lcd.backlight();
    lcd.setCursor(0, 0);
    lcd.print("LINHA ATIVA");

    gpio_init(SENSOR_PECA);
    gpio_set_dir(SENSOR_PECA, GPIO_IN);

    gpio_init(BOTAO_DEFEITO);
    gpio_set_dir(BOTAO_DEFEITO, GPIO_IN);
    gpio_pull_up(BOTAO_DEFEITO);

    gpio_init(BUZZER_ALERTA);
    gpio_set_dir(BUZZER_ALERTA, GPIO_OUT);

   
    gpio_set_function(SERVO_PIN, GPIO_FUNC_PWM);
    uint slice_num = pwm_gpio_to_slice_num(SERVO_PIN);
    pwm_set_clkdiv(slice_num, DIVIDER);
    pwm_set_wrap(slice_num, TOP);
    pwm_set_enabled(slice_num, true);
    

    set_servo_angle(SERVO_PIN, 0);

    Serial.begin(115200);
}

void loop() {
    bool peca_detectada = gpio_get(SENSOR_PECA);
    bool peca_defeituosa = !gpio_get(BOTAO_DEFEITO); 

    if (peca_detectada) {
        if (peca_defeituosa) {
           
            gpio_put(BUZZER_ALERTA, 1);
            set_servo_angle(SERVO_PIN, 0); 
            
            lcd.setCursor(0, 1);
            lcd.print("PECA DEFEITUOSA ");
            printf("ALERTA: Peca com defeito!\n");
        } else {
          
            gpio_put(BUZZER_ALERTA, 0);
            set_servo_angle(SERVO_PIN, 90);
            
            lcd.setCursor(0, 1);
            lcd.print("PECA OK         ");
            printf("Peca detectada: OK\n");
        }
    } else {
       
        gpio_put(BUZZER_ALERTA, 0);
        set_servo_angle(SERVO_PIN, 0);
        
        lcd.setCursor(0, 1);
        lcd.print("AGUARDANDO...   ");
    }

    sleep_ms(100); 
}
