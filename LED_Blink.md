Questo tutorial consente principalmente di tutto di provare se la libreria [WiringPi](#wiringpi-library) sia stata installata correttamente.

Replicato l'Hardware mostrato nella figura seguente e compilato ed eseguito il file presente nella cartella **blinkLED/blinkWiringPi.c**,
potrete vedere il LED accendersi e spegnersi (blink) ogni mezzo secondo.

```C
#include <wiringPi.h>
#include <stdio.h>

int main (void)
{
  printf("Start program\n");
  wiringPiSetup () ;
  pinMode (0, OUTPUT) ;
  while(1)
  {
    digitalWrite (0, HIGH) ; delay (500) ;
    printf("Set pin at HIGH level\n");
    digitalWrite (0,  LOW) ; delay (500) ;
    printf("Set pin at LOW level\n");
  }
  return 0 ;
}
```

[[https://github.com/TommasoPino/DIY_Domotic/blob/master/img/RPiBlinkLED_bb.png]]