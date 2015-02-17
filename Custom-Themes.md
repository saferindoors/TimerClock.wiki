#Custom Themes

Custom themes are standard css files similar to the default [display.css](https://github.com/saferindoors/TimerClock/blob/master/css/display.css). You only need to include styles you want to add or modify in your theme. Some basic examples are below.

##### Change background to red and font to blue:

    body{
        background-color: #FF0000;
        color: #0000FF;
    }

##### Make just the current time green:

    #current_time_container{
        color: green;
    }

##### Make the main feature (the countdown/big clock) red:

    #main_feature{
        color: red;
    }


The main feature has 3 font sizes defined by the classes `f_short`, `f_med` and `f_long`; use these to adjust the font size for different length text, especially if you use a custom font.