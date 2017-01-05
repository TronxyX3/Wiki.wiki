Configuration.h variable that differs from original Marlin

```

#ifndef MOTHERBOARD
#define MOTHERBOARD 			63 //or Melzi
#endif

#define	ADC_KEYPAD	        1
#define DISPLAY_START_PAGE	1
#define	EPR_MAGIC_ADDR		0
#define EPR_MAGIC_ID		86

#define BED_MAXTEMP 	    130
#define EXTRUDE_MINTEMP     150

const bool X_MIN_ENDSTOP_INVERTING = true; 
const bool Y_MIN_ENDSTOP_INVERTING = true; 
const bool Z_MIN_ENDSTOP_INVERTING = true; 
const bool X_MAX_ENDSTOP_INVERTING = false;
const bool Y_MAX_ENDSTOP_INVERTING = false;
const bool Z_MAX_ENDSTOP_INVERTING = false;

#define X_HOME_DIR      -1
#define Y_HOME_DIR      -1
#define Z_HOME_DIR      -1

#define INVERT_X_DIR    false       // for Mendel set to false, for Orca set to true

#define X_MAX_POS       225
#define X_MIN_POS       -18
#define Y_MAX_POS       225
#define Y_MIN_POS       -23
#define Z_MAX_POS       316
#define Z_MIN_POS       0

#define LEFT_PROBE_BED_POSITION     20
#define RIGHT_PROBE_BED_POSITION    160
#define BACK_PROBE_BED_POSITION     160
#define FRONT_PROBE_BED_POSITION    20

#define ABL_PROBE_PT_1_X          20
#define ABL_PROBE_PT_1_Y          160
#define ABL_PROBE_PT_2_X          20
#define ABL_PROBE_PT_2_Y          10
#define ABL_PROBE_PT_3_X          180
#define ABL_PROBE_PT_3_Y          10

#define X_PROBE_OFFSET_FROM_EXTRUDER      -32
#define Y_PROBE_OFFSET_FROM_EXTRUDER      -10
#define Z_PROBE_OFFSET_FROM_EXTRUDER      -0.5

#define Z_RAISE_BEFORE_HOMING             10      
#define XY_TRAVEL_SPEED                   6000
#define Z_RAISE_BEFORE_PROBING            10
#define Z_RAISE_BETWEEN_PROBINGS          2

#define Z_SAFE_HOMING_X_POINT (X_MAX_POS/2)
#define Z_SAFE_HOMING_Y_POINT (Y_MAX_POS/2)

#define DEFAULT_AXIS_STEPS_PER_UNIT   {100, 100, 400,90} // default steps per unit for P802
#define DEFAULT_MAX_FEEDRATE          {400, 400, 4, 50}  // (mm/sec)
#define DEFAULT_MAX_ACCELERATION      {3000,3000,1000,5000} // X, Y, Z, E maximum start speed for accelerated moves. E default values are good for Skeinforge 40+, for older versions raise them a lot.
#define DEFAULT_ACCELERATION          1000 // X, Y, Z and E max acceleration in mm/s^2 for printing moves
#define DEFAULT_RETRACT_ACCELERATION  3000 // X, Y, Z and E max acceleration in mm/s^2 for retracts

#define Z_PROBE_OFFSET_RANGE_MAX 		0
#define REPRAPWORLD_KEYPAD
#define REPRAPWORLD_KEYPAD_MOVE_STEP 5.0
#define ENCODER_PULSES_PER_STEP			1
#define ENCODER_STEPS_PER_MENU_ITEM		4

```