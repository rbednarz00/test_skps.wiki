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

Inicjalizacja połączenia I2C w C:

`int file;`

`char *filename = "/dev/i2c-1";`

`if ((file = open(filename, O_RDWR)) < 0) {`

`    perror("Failed to open the i2c bus");`

`    exit(1);}`

`int addr = adres;`          // adres urządzenia odczytany po wykonaniu polecenia `i2cdetect -y 1`

`if (ioctl(file, I2C_SLAVE, addr) < 0) {'

`    printf("Failed to acquire bus access and/or talk to slave.\n");'

`    exit(1)};'