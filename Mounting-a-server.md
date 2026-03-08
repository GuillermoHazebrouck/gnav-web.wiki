The system has been designed so that any club can mount and manage their own server covering their local region. In the current version, G-NAV is meant to cover a limited geographical area, not the whole earth. The datasets should therefore be centered on your intended home position. This limitation comes at some cost, but it makes the app very simple, lightweight and performant. If you need to cover a very large region, you need to define split it in more than one server.

**Hardware and operating system requirements**

To mount a server you will need a PC with internet connection running Linux OS. The system consumes very little resources and can perfectly run in a small PC of reduced power consumption. An Intel i5 kind of processor with access to 4GB of RAM should be more than sufficient.

The development and testing is done on Debian 12, which is a highly recommended option due to its stability.

**Connectivity**

For the system to become available though the internet, you will need either a public IP or a kind of data tunnel. Several internet service providers (such as Cloudflare) offer public URL's at a democratic price and coupled to data tunneling services.

You install their gateway software following their procedures and then you can channel different subdomains to different TCP ports, allowing you to run several G-NAV services in parallel. You could do this to cover different regions of interest.

The internet service provider will also guide you in the creation of the necessary encryption keys to protect the connection with your clients.

**Software requirements**

To run the G-NAV sever, you will need at least the gnatcoll and gnutls libraries. It is however recommended to install the full Ada development Toolchain, including gnatmake, gprbuild and gnatcoll. By having all this, you can easily recompile the full server.

In Debian, for instance, you can install the server compiling toolchain by running the next commands:
```
sudo apt install gnutls
sudo apt install gnat gprbuild gnatcoll
```
Then you go to the server directory *gnav-web/gnav-server/* and build the server project using gprbuild:
```
gprbuild gnav_server.gpr
```
