Welcome to the virtualbox-6.0 wiki!

# Installation:
   ## Prerequisite:
      1. chroot jail (optional to test)
      2. git
      3. dependency packages 
          GCC 3.3.3 or later (except for the GCC 4.0.x series). GCC 4.4.1 is recommended.
          as86 (real mode assembler, usually part of the dev86 or bin86 package.)
          bcc (Bruce Evans C Compiler; often part of the dev86 package; only required for VBox < 4.2)
          Note: The bcc compiler contained in openSUSE10.2 as part of dev86-0.16.0-218 is known to generate broken code. Unfortunately, bcc -v is not supported.
          IASL (Intel ACPI compiler)
          xsltproc (libxslt, XML style sheet processor)
          libxml2 (required for VBox version >= 1.6, XML file handling)
          libxslt1 (required for VBox version >= 1.6, XML file transformation)
          libXcursor (required to support color mouse pointers in the guest)
          libxinerama
          librandr
          Qt 4.x.y (with x >= 4, including the OpenGL part, required for VBox version > 3.0)
          libIDL
          libSDL (SDL frontend)
          ALSA (audio backend)
          PulseAudio (audio backend)
          libhal (detect host floppy/DVD)
          libcap (CAP_NET_RAW for ICMP sockets in NAT)
          libdevmapper
          libpam0g (PAM support for the guest additions, required for VBox version >= 3.2)
          python-dev (Python bindings)
          gsoap (webservice API, version 2.8.50 or higher)
          Java SE 6 JDK (Java API bindings, both webservice and XPCOM)
          Xmu (for OpenGL)
          Mesa (for OpenGL)
          cURL (version 7.16.1 or higher, required for VBox version >= 3.0)
          Java JDK (required to generate the Java bindings)
          makeself (for creating the generic installer package, required for VBox version >= 4.0)
          pdflatex (normally provided by texlive-latex-base) 
          ia32-libs (various libraries needed for compiling the 32-bit guest additions)
          libc6-dev-i386 (libc6 i386 development headers)
          lib32gcc1 (gcc support for i386)
          gcc-multilib (gcc support for i386)
          lib32stdc++6 (libstdc++ for i386)
          g++-multilib (g++ support for i386) 

          bcc -  libcc1-0 - GCC cc1 plugin for GDB

 apt install  gcc g++ libcc1-0 iasl xsltproc uuid-dev zlib1g-dev libidl-dev \
              libsdl1.2-dev libxcursor-dev libasound2-dev libstdc++5 \
              libhal-dev libpulse-dev libxml2-dev libxslt1-dev \
              python-dev libqt4-dev qt4-dev-tools libcap-dev \
              libxmu-dev mesa-common-dev libglu1-mesa-dev \
              linux-kernel-headers libcurl4-openssl-dev libpam0g-dev \
              libxrandr-dev libxinerama-dev libqt4-opengl-dev makeself \
              libdevmapper-dev default-jdk *python-central* \
              texlive-latex-base \
              texlive-latex-extra texlive-latex-recommended \
              texlive-fonts-extra texlive-fonts-recommended \

              *ia32-libs* *libc6-dev-i386* *lib32gcc1* gcc-multilib \
                *lib32stdc++6*  g++-multilib
              libssl-dev  libvpx-dev  libopus-dev  libqt5core5a qt5-default
              linux-headers-$(uname -r) libqt5x11extras5-dev
   libqt5x11extras5-dev 
              
 sudo apt-get install dkms iasl xsltproc libxml2-dev libidl-dev libcurl4-openssl-dev libssl-dev libvpx-dev libpng12-dev libsdl1.2-dev libxcursor-dev libxinerama-dev libxrandr-dev libxmu-dev qt5-default python-dev libdevmapper-dev libcap-dev gcc-multilib makeself libpam0g-dev libqt5x11extras5-dev default-jdk texlive-full qttools5-dev-tools        



788b8321096ca6f86658ec1d9ae7a72e *VirtualBox-4.0.28.tar.bz2   
