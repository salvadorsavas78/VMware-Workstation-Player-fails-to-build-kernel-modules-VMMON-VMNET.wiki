Welcome to the VMware-Workstation-Player-fails-to-build-kernel-modules-VMMON-VMNET wiki!

VMware Workstation/Player fails to build kernel modules VMMON & VMNET
sudo wget https://github.com/mkubecek/vmware-host-modules/archive/workstation-15.5.1.tar.gz

--2021-02-16 08:56:12--  https://github.com/mkubecek/vmware-host-modules/archive/workstation-15.5.1.tar.gz
github.com (github.com) çözümleniyor... 140.82.121.3
github.com (github.com)[140.82.121.3]:443 bağlanılıyor... bağlantı kuruldu.
HTTP isteği gönderildi, yanıt bekleniyor... 302 Found
Yer: https://codeload.github.com/mkubecek/vmware-host-modules/tar.gz/workstation-15.5.1 [izleyen]
--2021-02-16 08:56:12--  https://codeload.github.com/mkubecek/vmware-host-modules/tar.gz/workstation-15.5.1
codeload.github.com (codeload.github.com) çözümleniyor... 140.82.121.9
codeload.github.com (codeload.github.com)[140.82.121.9]:443 bağlanılıyor... bağlantı kuruldu.
HTTP isteği gönderildi, yanıt bekleniyor... 200 OK
Uzunluk: belirtilmeyen [application/x-gzip]
Kayıt yeri: `workstation-15.5.1.tar.gz'

workstation-15.5.1.tar.gz        [     <=>                                    ] 440,30K   401KB/s    içinde 1,1s

2021-02-16 08:56:14 (401 KB/s) - `workstation-15.5.1.tar.gz' kaydedildi [450865]

sudo tar -xzf workstation-15.5.1.tar.gz
cd vmware-host-modules-workstation-15.5.1/

salvadorsavas@pardus:~/vmware-host-modules-workstation-15.5.1$ sudo tar -cf vmmon.tar vmmon-only
salvadorsavas@pardus:~/vmware-host-modules-workstation-15.5.1$ sudo tar -cf vmnet.tar vmnet-only
salvadorsavas@pardus:~/vmware-host-modules-workstation-15.5.1$ sudo cp -v vmmon.tar vmnet.tar /usr/lib/vmware/modules/source/
'vmmon.tar' -> '/usr/lib/vmware/modules/source/vmmon.tar'
'vmnet.tar' -> '/usr/lib/vmware/modules/source/vmnet.tar'

./vmware-host-modules-workstation-15.5.1$ sudo vmware-modconfig --console --install-all
[AppLoader] GLib does not have GSettings support.
Stopping VMware services:
   VMware Authentication Daemon                                        done
   VM communication interface socket family                            done
   Virtual machine communication interface                             done
   Virtual machine monitor                                             done
   Blocking file system                                                done
make: Entering directory '/tmp/modconfig-3QiXdp/vmmon-only'
Using kernel build system.
/usr/bin/make -C /lib/modules/4.19.0-13-amd64/build/include/.. SUBDIRS=$PWD SRCROOT=$PWD/. \
  MODULEBUILDDIR= modules
make[1]: Entering directory '/usr/src/linux-headers-4.19.0-13-amd64'
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/linux/driverLog.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/linux/driver.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/linux/hostif.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/common/memtrack.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/common/apic.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/common/statVarsVmmon.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/common/vmx86.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/common/sharedAreaVmmon.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/common/cpuid.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/common/task.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/common/comport.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/common/phystrack.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/vmcore/moduleloop.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/bootstrap/monLoaderVmmon.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/bootstrap/monLoader.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/bootstrap/vmmblob.o
  CC [M]  /tmp/modconfig-3QiXdp/vmmon-only/bootstrap/bootstrap.o
  LD [M]  /tmp/modconfig-3QiXdp/vmmon-only/vmmon.o
  Building modules, stage 2.
  MODPOST 1 modules
  CC      /tmp/modconfig-3QiXdp/vmmon-only/vmmon.mod.o
  LD [M]  /tmp/modconfig-3QiXdp/vmmon-only/vmmon.ko
make[1]: Leaving directory '/usr/src/linux-headers-4.19.0-13-amd64'
/usr/bin/make -C $PWD SRCROOT=$PWD/. \
  MODULEBUILDDIR= postbuild
make[1]: Entering directory '/tmp/modconfig-3QiXdp/vmmon-only'
make[1]: 'postbuild' is up to date.
make[1]: Leaving directory '/tmp/modconfig-3QiXdp/vmmon-only'
cp -f vmmon.ko ./../vmmon.o
make: Leaving directory '/tmp/modconfig-3QiXdp/vmmon-only'
make: Entering directory '/tmp/modconfig-3QiXdp/vmnet-only'
Using kernel build system.
/usr/bin/make -C /lib/modules/4.19.0-13-amd64/build/include/.. SUBDIRS=$PWD SRCROOT=$PWD/. \
  MODULEBUILDDIR= modules
make[1]: Entering directory '/usr/src/linux-headers-4.19.0-13-amd64'
  CC [M]  /tmp/modconfig-3QiXdp/vmnet-only/driver.o
  CC [M]  /tmp/modconfig-3QiXdp/vmnet-only/hub.o
  CC [M]  /tmp/modconfig-3QiXdp/vmnet-only/userif.o
  CC [M]  /tmp/modconfig-3QiXdp/vmnet-only/netif.o
  CC [M]  /tmp/modconfig-3QiXdp/vmnet-only/bridge.o
  CC [M]  /tmp/modconfig-3QiXdp/vmnet-only/procfs.o
  CC [M]  /tmp/modconfig-3QiXdp/vmnet-only/smac_compat.o
  CC [M]  /tmp/modconfig-3QiXdp/vmnet-only/smac.o
  CC [M]  /tmp/modconfig-3QiXdp/vmnet-only/vnetEvent.o
  CC [M]  /tmp/modconfig-3QiXdp/vmnet-only/vnetUserListener.o
  LD [M]  /tmp/modconfig-3QiXdp/vmnet-only/vmnet.o
  Building modules, stage 2.
  MODPOST 1 modules
  CC      /tmp/modconfig-3QiXdp/vmnet-only/vmnet.mod.o
  LD [M]  /tmp/modconfig-3QiXdp/vmnet-only/vmnet.ko
make[1]: Leaving directory '/usr/src/linux-headers-4.19.0-13-amd64'
/usr/bin/make -C $PWD SRCROOT=$PWD/. \
  MODULEBUILDDIR= postbuild
make[1]: Entering directory '/tmp/modconfig-3QiXdp/vmnet-only'
make[1]: 'postbuild' is up to date.


Download the replacement files:

wget https://github.com/mkubecek/vmware-host-modules/archive/workstation-15.5.1.tar.gz
Extract the files:

tar -xzf workstation-15.5.1.tar.gz
cd into directory:

cd vmware-host-modules-workstation-15.5.1/
Create tar files of the modules:

tar -cf vmmon.tar vmmon-only
tar -cf vmnet.tar vmnet-only
Copy files to /usr/lib/vmware.modules.source (elevated privileges needed):

sudo cp -v vmmon.tar vmnet.tar /usr/lib/vmware/modules/source/
Install modules (elevated privileges needed):

sudo vmware-modconfig --console --install-all
make[1]: Leaving directory '/tmp/modconfig-3QiXdp/vmnet-only'
cp -f vmnet.ko ./../vmnet.o
make: Leaving directory '/tmp/modconfig-3QiXdp/vmnet-only'
Starting VMware services:
   Virtual machine monitor                                             done
   Virtual machine communication interface                             done
   VM communication interface socket family                            done
   Blocking file system                                                done
   Virtual ethernet                                                    done
   VMware Authentication Daemon                                        done
   Shared Memory Available                                             done
