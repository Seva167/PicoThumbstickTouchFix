<ins>English</ins> · [Русский](https://github.com/Seva167/PicoThumbstickTouchFix/blob/main/README.ru.md)

---

# Thumbstick touch gesture fix for pico 4 controllers.

## What is this?
Thumbsticks touch sensors on pico controllers tend do get stuck in pressed state quite often which causes stuck hand gestures in games like VRChat.
My friend found a somewhat simple way to fix this with a bit of solder.

## Instructions
> [!CAUTION]
> You will be tinkering with hardware. Be careful when opening controllers and when handling ribbon cables.

### You will need
  - Spudger
  - Soldering iron
  - Flux
  - Solder
  - Tweezers (for ribbon cable)
  - Pliers
  - PH00 or PH000 (Philips) screwdrivers (what works for you)
  - Steady hands

<details>
  <summary>Pico 4 controller</summary>

  1. **Pull batteries out**
  2. **Use spudger to unclip case**

     <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/1.jpg"/>
     <img height=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/2.jpg"/>
  3. **Pull spudger in and unclip it fully**

     <img height=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/3.jpg"/>
  4. **Start unclipping ring on other side**

     <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/4.jpg"/>
  5. **Continue to grip button**

     <img height=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/5.jpg"/>
  6. **Grip button is a bit trickier: put spudger into seam above grip button while pulling left side apart and unclip it**

     <img height=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/6.jpg"/>
  7. **Be careful with the ribbon cable near buttons**

     <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/7.jpg"/>
  8. **Ribbon cable is glued with double sided tape. Carefully lift the ribbon cable, pulling it away from tape**

     <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/8.jpg"/>
     <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/9.jpg"/>
  9. **Open ribbon cable connector and lightly pull it up and away from connector**

     <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/10.jpg"/>

     Should be like this

     <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/11.jpg"/>
  10. **You've opened the controller**

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/12.jpg"/>
  11. **Unscrew these 2 screws**

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/13.jpg"/>
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/14.jpg"/>
  12. **You've unscrewed the culprit**

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/15.jpg"/>
  13. **You need to bend this piece away from spring for good electrical contact with metal pad on the board**

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/16.jpg"/>

      Do it like this. If it is damaged, even it out with pliers.
      
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/17.jpg"/>
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/18.jpg"/>

      Should be like this.
      
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/19.jpg"/>
  14. **Next, put a bit of flux here and put a small drop of solder**

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/20.jpg"/>
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/21.jpg"/>
  15. **Pull the spring out. Everything should look like this.**

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/22.jpg"/>

      Before and after

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/15.jpg"/>
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/23.jpg"/>
  16. **Time to assemble everything back. Put the spring piece back and screw it to the board.**

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/24.jpg"/>
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/25.jpg"/>

      **Put the stick on it. Should look like this**
      
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/26.jpg"/>
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/27.jpg"/>
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/28.jpg"/>

  17. **Connect ribbon cable back to its connector, close the connector, pushing ribbon cable onto double sided tape. Push controller pieces together**

      **Done!**
</details>

<details>
  <summary>Pico 4 Ultra controller</summary>

  **I don't have it, but this fix is possible with it.**
  
  **Disassembling it should be roughly the same if not easier. After you've opened it, the thumbstick should be identical, so proceed with step 10**
</details>

## Credits
  - Seva167 - repo and documentation
  - HECU FOX - the fix itself