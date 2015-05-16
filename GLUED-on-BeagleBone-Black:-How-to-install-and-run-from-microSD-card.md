1. Populate uSD with glued's ./mkdisk (follow the glued/README.md instructions with one of the lctr-b2xx systems)
2. Insert uSD on BBB (do not power it up)
3. Get a 5V power transformer + a USB <-> TTL cable (e.g., FTDI cable: https://www.adafruit.com/products/70)
4. Open a terminal emulator with 115200, 8n1 (e.g., gtkterm -p /dev/ttyUSB0 -s 115200)
5. Connect everything except the power transformer
6. Press a black button in BBB near USB connector, and keep pressing it while powering BBB
7. Release black button when you read "Uncompressing Kernel" or similar
8. After arriving to the shell you will mount the boot partition of the internal flash. Here's how:
   * ls /dev/mmc*                                                                                                            
     You should see something like:                                                                                          
     /dev/mmcblk0       /dev/mmcblk0p3     /dev/mmcblk1boot1
     /dev/mmcblk0p1     /dev/mmcblk1       /dev/mmcblk1p1
     /dev/mmcblk0p2     /dev/mmcblk1boot0  /dev/mmcblk1p2                                                                    
   * mount /dev/mmcblk1p1 /mnt                                                                                            
   * ls /mnt                                                                                                              
     You should see something like:                                                                                          
     App          Drivers      LICENSE.txt  README.md    autorun.inf  uEnv.txt
     Docs         ID.txt       MLO          START.htm    u-boot.img                                                          
   * Delete everything: rm -rf /mnt/*                                                                                      
   * cp /boot/MLO /boot/u-boot.img /mnt                                                                                    
   * umount /mnt                                                                                                          
   * sync                                                                                                                  
   * sync                                                                                                                  
   * halt                                                                                                                 
9. Power off                                                                                                                
              
                                                                                                          
Now you should be able to use it normally. Start it without pressing the button and ssh to it for remote access.
