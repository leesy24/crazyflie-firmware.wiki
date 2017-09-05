
```
bitcraze@bitcraze-vm:~/projects/crazyflie-firmware$ git diff
diff --git a/src/deck/drivers/src/flowdeck.c b/src/deck/drivers/src/flowdeck.c
index b1c4ce1..a73db97 100644
--- a/src/deck/drivers/src/flowdeck.c
+++ b/src/deck/drivers/src/flowdeck.c
@@ -24,6 +24,7 @@
  */
 /* flowdeck.c: Flow deck driver */
 #include "deck.h"
+#include "uart1.h"
 #include "debug.h"
 #include "system.h"
 #include "log.h"
@@ -251,14 +252,22 @@ static void InitRegisters()
   registerWrite(0x54, 0x00);
 }
 
+static int accX = 0;
+static int accY = 0;
+
 static void pamotionTask(void *param)
 {
+  DEBUG_PRINT("pamotionTask started!\n");
+
   systemWaitStart();
 
   while(1) {
     vTaskDelay(10);
 
     readMotion(&currentMotion);
+    accX += currentMotion.deltaX;
+    accY += currentMotion.deltaY;
+    uart1Printf("PosXY=\t%d\t%d\t%d\t%d\r\n", accX, accY, currentMotion.deltaX,
 
     // Flip motion information to comply with sensor mounting
     // (might need to be changed if mounted diffrently)
@@ -314,6 +323,8 @@ static void pamotionInit()
 {
   if (isInit) return;
 
+  uart1Init(115200);
+
   // Initialize the VL53 sensor using the zRanger deck driver
   const DeckDriver *zRanger = deckFindDriverByName("bcZRanger");
   zRanger->init(NULL);
diff --git a/src/deck/drivers/src/vl53l0x.c b/src/deck/drivers/src/vl53l0x.c
index 5c4954b..c4e14cf 100644
--- a/src/deck/drivers/src/vl53l0x.c
+++ b/src/deck/drivers/src/vl53l0x.c
@@ -31,6 +31,7 @@
 
 #include "deck.h"
 #include "system.h"
+#include "uart1.h"
 #include "debug.h"
 #include "log.h"
 #include "param.h"
@@ -167,6 +168,8 @@ bool vl53l0xTest(void)
 
 void vl53l0xTask(void* arg)
 {
+  DEBUG_PRINT("vl53l0xTask started!\n");
+
   systemWaitStart();
   TickType_t xLastWakeTime;
 
@@ -176,6 +179,7 @@ void vl53l0xTask(void* arg)
   while (1) {
     xLastWakeTime = xTaskGetTickCount();
     range_last = vl53l0xReadRangeContinuousMillimeters();
+    uart1Printf("distance=%d\r\n", range_last);
 
     // check if range is feasible and push into the kalman filter
     // the sensor should not be able to measure >3 [m], and outliers typically
```