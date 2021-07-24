Welcome to the Marlin-for-Labists wiki!

---

## What's working

* Basic 3D print
   * test printed some simple stuff.
* LCD Screen
   * Touch works
* Serial (read-only)
   * Use putty with baud-rate 115200, check [Implicit CR in every LF](http://the.earth.li/~sgtatham/putty/0.60/htmldoc/Chapter4.html#config-crlf).

## Workarounds

### Screen Touch Handling

If for some reason the touch screen does not handle touch correctly, you can rebuild the firmware to force calibration on startup:

```diff
diff --git a/Marlin/src/lcd/marlinui.h b/Marlin/src/lcd/marlinui.h
index 085e2e0b7e..95784953d3 100644
--- a/Marlin/src/lcd/marlinui.h
+++ b/Marlin/src/lcd/marlinui.h
@@ -236,7 +236,7 @@ public:
 
   #if BOTH(HAS_LCD_MENU, TOUCH_SCREEN_CALIBRATION)
     static void check_touch_calibration() {
-      if (touch_calibration.need_calibration()) currentScreen = touch_calibration_screen;
+      currentScreen = touch_calibration_screen;
     }
   #endif
 

```

### Known issues

* TBW

