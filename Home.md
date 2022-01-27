# Opis projektu

## Założenia działania
Celem naszego projektu było użycie przetwornika cyfrowo analogowego (mcp4728) do sterowanie diodą dwukolorową.

## Sposób podłączenia
Wejścia na DAC: 
* VCC, GND podłączamy odpowiednio do napięcia i masy. 
* SCL podłączamy do pinu 5
* SDA podłączamy do pinu 3

Dwa wybrane wyjścia DAC podłączamy przez rezystor do wejść diody. Natomiast trzecią nóżkę diody podłączamy do masy.

## Aktywacja I2C na OpenWRT

W folderze boot znajduje się plik config.txt. Należy wpisać do niego następujące linijki:

dtparam=i2c_arm=on

dtparam=i2c0=on

dtparam=i2c1=on

dtparam=spi=on

dtparam=i2s=on

Następnie należy wykonać polecenia:
`opkg update`
`opkg install i2c-tools kmod-i2c-gpio kmod-i2c-gpio-custom kmod-i2c-algo-bit kmod-i2c-algo-pcf kmod-i2c-bcm2708 kmod-i2c-bcm2835 kmod-i2c-core kmod-i2c-gpio kmod-i2c-gpio-custom kmod-i2c-mux`


Kolejnym krokiem jest sprawdzenie czy po wykonaniu polecenia:
`i2cdetect -y 1`
Pojawia się adres naszego urządzenia, jeśli nie to należy sprawdzić czy dobrze podłączyliśmy urządzenia.


## Przetwornik cyfrowo-analogowy
Przetwornik cyfrowo analogowy komunikuje się poprzez magistralę I2C (pozwala ona komunikować się z wieloma urządzeniami podłączonymi za pomocą
magistrali o dwóch liniach SDA i SCL oraz masy).

Przydatne biblioteki
```
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <stdint.h>
#include <fcntl.h>
#include <stdbool.h> 
#include <time.h>
#include <sys/ioctl.h>
#include <linux/i2c-dev.h>
```

Inicjalizacja połączenia I2C w C:
```
int file_i2c;
char *filename = "/dev/i2c-1";
if ((file_i2c = open(filename, O_RDWR)) < 0) {
    perror("Failed to open the i2c bus");
    exit(1);}
int addr = adres;`         // adres urządzenia odczytany po wykonaniu polecenia `i2cdetect -y 1`
if (ioctl(file_i2c, I2C_SLAVE, addr) < 0) {
    printf("Failed to acquire bus access and/or talk to slave.\n");
    exit(1)};
```


Wiadomość do aktualizacji wyjść analogowych: 00000000 00001000
```
/* aktualizacja wyjść*/
{
   unsigned char buffer[3];

   buffer[0]=0x00;
   buffer[1]=0x08;

   if (write(file_i2c, buffer, 2) != 2) error("readI2c Failed to read from the i2c bus.\n");
}
```

Zapis nowej wartości na wybrany kanał DAC - kanały od 1 (A) do 4 (D)
```
{
   unsigned char buffer[3];

   /* pierwszy bajt to 01011XX0, gdzie XX to adres kanału 00 to kanał A, 01:B, 10:C, 11:D */
   buffer[0]=0x58 | ((channel-1) << 1);
   /* kolejne dwa bajty to XPPYDDDD DDDDDDDD, gdzie X Vref przyjęto 0 (0 gdy Vdd, a jeden gdy 2,048), Y to wzmocnienie przyjęto 0 (może przyjmować wartość 0 gdy wynosi 1 oraz 1 gdy wynosi 2, PP to tryb: normalny tryb to 00) && D to nowa wartość napięcia: value) */
   buffer[1] = (((value >> 8) & 0x0F);
   buffer[2] = value & 0xFF;
   if (write(file_i2c, buffer, 3) != 3) error("readI2c Failed to read from the i2c bus.\n");
}
```
Aby sterować światłem diody należy wykorzystać zmianę wartości na wybranym kanale DAC, dla kanałów podłączonych do diody, a następnie wywołać funkcje aktualizującą wyjścia. Nowe wartości na wyjściach podaje użytkownik, wartości te są z zakresu 0-4095mV.

W razie potrzeby innych punkcji można skorzystać z datasheet dla mcp4728, gdzie są opisane wiadomości dla pozostałych funkcji.


## Stworzenie pakietu 
1. Pobieramy SDK i wypakowujemy go.
2. Modyfikacja bazowego pakietu (z wykładów): podmiana pliku c, zamiana nazwy pakietu w makefile oraz:
```
W sekcji Package/$(PKG_NAME) dodanie DEPENDS:= +libgpiod
W sekcji Build/Compile dodanie w 2 linijce -lgpiod
```
3. Jeżeli nie jest zainstalowana biblioteka libgpiod:
```
scripts/feeds update
scripts/feeds install libgpiod
```
4. W folderze z rozpakowanym SDK na końcu zbioru "feeds.conf.default" dopisujemy linię:
`src-link {nazwa} {ścieżka do folderu z pakietem}`

5. Wykonujemy polecenia:
```
export LANG=C
scripts/feeds update {nazwa}
scripts/feeds install -p {nazwa} -a
```
6. Wybranie pakietów do kompilacji (`make menuconfig`)
7. Kompilacja pakietu poleceniem make package/{nazwa pakietu}/compile
8. Tak stworzony pakiet (znajduje się w katalogu bin/packages/aarch64_cortex-a72/{nazwa pakietu}/{nazwa pliku ipk}.ipk) można przenieść na RP4.
9. Na RP4 wykonujemy polecenie `opkg install {pakiet}.ipk` a następnie możemy uruchomić pakiet wpisując jego nazwę.
`
