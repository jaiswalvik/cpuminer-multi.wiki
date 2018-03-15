Welcome to the cpuminer-multi RPi wiki!
* `$ sudo -i`
* `$ apt-get update -y`
* `$ apt install autoconf libcurl4-openssl-dev libjansson-dev openssl libssl-dev gcc gawk automake git -y`
* `$ git clone https://github.com/jaiswalvik/cpuminer-multi`
* `$ cd cpuminer-multi`
* `$ ./autogen.sh`
* If you have Raspberry 2 (V1.1): Broadcom BCM2836 ARMv7 Quad Core 32bit Processor, running at 900MHz.`$ ./configure CFLAGS="-Ofast -mtune=cortex-a7 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard -ffast-math" CXXFLAGS="-Ofast -mtune=cortex-a7 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard -ffast-math"`
* If you have Raspberry 3 `$ ./configure CFLAGS="-Ofast -mtune=cortex-a53 -mcpu=cortex-a53 -mfloat-abi=hard -mfpu=neon-fp-armv8 -mneon-for-64bits -ffast-math" CXXFLAGS="-Ofast -mtune=cortex-a53 -mcpu=cortex-a53 -mfloat-abi=hard -mfpu=neon-fp-armv8 -mneon-for-64bits -ffast-math"`
* Launch the "make" command to force the code to compile always `$ make --always-make`
* `$ ./minerd -a cryptonight -o stratum+tcp://xmr-eu1.nanopool.org:14444 -u username -p password`