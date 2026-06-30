clear;
dx = 500;   
x = 0;
dy = 500;
y = 0;
d = 0;
N = 127;
l = 0;
Tn1 = 130;
Tn2 = 178;

# -------------------------------------------------
# Fixed x positions for columns
# -------------------------------------------------
x_laser   = 0;
y_laser   = 500;
x_inSC    = x_laser + dx;
x_MZM      = x_inSC + dx;
x_OPT     = x_MZM + dx;
x_outSC   = x_OPT+ dx;
x_OSA     = x_outSC + dx;
y_OSA     = 0;

# ================================
# LASER
# ================================
addelement("CW laser");
set("name", "Lazer");
set("x position", x_laser);
set("y position", y_laser);
# ================================
# INPUT STAR COUPLER 
# ================================
addelement("Optical N Port S-Parameter");
set("name", "input star coupler");
set("load from file", true);
set("s parameters filename","/home/prathersim/Documents/WagaIsHere/Sparastarcouplerin.txt");
set("x position", x_inSC );

connect("Lazer","output","input star coupler","port 2");

# ================================
# MZMs + AWGS
# ================================

for (i= 1:N) {
      # row position for this arm
    y_i = (i-1)*dy;

    v = 3 + i;
    out_port = "port " + num2str(v);

# ================================
# MZMs
# ================================   
    mzm_name = "MZM_" + num2str(i);
    addelement("Mach-Zehnder Modulator");
    set("name", mzm_name);               # give unique name
    set("modulator type",   "dual drive");
    set("dc bias source",   "internal");
    set("pi dc voltage",    4);
    set("bias voltage 1", 0);
    set("bias voltage 2", 0);
    set("extinction ratio", 30);
    set("insertion loss",   6);
    set("phase shift",      0);
    set("x position", x_MZM);
    set("y position", y_i);
    
    connect("input star coupler", out_port, mzm_name, "input");
    
## ================================
## Modulating Sin Wave 1
## ================================   
    MSpower1 = "MSpower1_" + num2str(i);
    addelement("Sine Wave");
    set("name", MSpower1);
    set("amplitude", 1);
    set("y position", y_i);
    
    connect(mzm_name, "modulation 1", MSpower1, "output");
    
## ================================
## Modulating Sin Wave 2 
## ================================   
    MSpower2 = "MSpower2_" + num2str(i);
    addelement("Sine Wave");
    set("name", MSpower2);
    set("amplitude", 0);
    set("y position", y_i);
    
    connect(mzm_name, "modulation 2", MSpower2, "output"); 
       
# ================================
# SECOND WAVEGUIDES
# ================================   
    name2 = "SWsecond_" + num2str(i);
    addelement("Straight Waveguide");
    set("name", name2);
    set("length", l);
    set("x position", x_OPT);
    set("y position", y_i);
    
    connect(mzm_name, "output", name2, "port 1");
    
       l = l + 5.1*10^-3;}
       
 #================================
 #Delay lines
 #================================   
    #name2 = "Delayline_" + num2str(i);
    #addelement("Optical Delay");
    #set("name", name2);
    #set("delay", d);
    #set("x position", x_OPT);
    #set("y position", y_i);
    
    #connect(mzm_name, "output", name2, "port 1");
    
       #d = d + 57.8*10^-12;}
       
# ================================
# OUTPUT STAR COUPLER (3→1)
# ================================
addelement("Optical N Port S-Parameter");
set("name","output star coupler");
set("load from file", true);
set("s parameters filename","/home/prathersim/Documents/WagaIsHere/Sparastarcouplerout.txt");  
set("x position", x_outSC);
for (i = 1:N) {
    SW_name = "SWsecond_" + num2str(i);
    swport     = "port " + num2str(i);

    connect(SW_name, "port 2", "output star coupler", swport);
}

# ================================
#OPTICAL SIGNAL ANALYZER
# ================================
for (i = 128:178){
   OSANAME = "OSA_" + num2str(i);
   swoutport = "port " + num2str(i);
addelement("Optical Spectrum Analyzer");
set("name", OSANAME);
set("limit frequency range", true);
set("start frequency", 191*10^12);
set("stop frequency", 195*10^12);
set("x position", x_OSA);
set("y position", y_OSA);
y_OSA = y_OSA + 100;
connect("output star coupler", swoutport, OSANAME, "input");
Powermeter = "Powermeter_" + num2str(i);
   addelement("Optical Power Meter");
   set("name", Powermeter);
   set("x position", x_OSA);
   set("y position", y_OSA);
   connect("output star coupler", swoutport, Powermeter, "input");
}
# ================================
# FINAL LAYOUT REFRESH
# ================================
redraw;

?"AWG + MZM network created successfully.";
