# <span style="color:blue"></span>
<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/logo.png" width="300" title="hover text">
</p>



The **display mode** allows you to watch your signals, easily switching between them.

Thanks to an interactive interface, you can filter your signal, select some locations to show, watch different epochs and verify any variation during the time, change the showed amount of time and, finally, save a segment of any signal.

<br><br><br><br>

# <span style="color:black">The directory</span>

First of all, in the following interface you have to select the **directory** which contains all your signals.

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/directory.png" width="700" title="hover text">
</p>

Here you can insert the name of the directory (with its path) in the text box, or search it on your computer through the button next to it.

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/directory_button_cursor.png" width="700" title="hover text">
</p>

Note that if you have switched between study modalities, for example if you computed a guided study or if you used it before in the same session, you will find the previously setted data directory in the text box, so you can change or use it again.

Now you can push the _Next >_ button and go to watch your signals.

<br><br><br><br>

# <span style="color:blue">Display the signals</span>

In the following interface you can watch the first of the signals' files contained in your data directory.

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/display.png" width="1000" title="hover text">
</p>

Let's learn how this interface works

## <span style="color:blue"></span>

To **switch between signals** you can use the _< Previous_ button to show the previous case, or the _Next >_ button to show the following one.

Otherwise, it is possible to select a specific time series, through the 👤 button on the toolbar.

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/subjects_switch.png" width="1000" title="hover text">
</p>


To **manually translate forward and back** the time series, you can use the _arrows_ buttons.

<p align="center">
     <img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/manual_time.png" width="1000" title="hover text">
</p>

Here, you can go a _second_ or an _epoch_ forward or backwards with the internal buttons or to the external ones, respectively.

In this case an epoch is intended as the same amount of time as the one showed by the interface.

You can also continuously and automatically go forward and backwards in time by pushing the arrows button in the toolbar of this interface.

<p align="center">
     <img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/automatic_time.png" width="1000" title="hover text">
</p>

Through the toolbar you can also show a **chosen istant** of time, go to the **end** of the signal or to its **beginning**.

<p align="center">
     <img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/show_time.png" width="1000" title="hover text">
</p>

## <span style="color:blue"></span>

To have a better look to the signal, you can choose the **amount of time to show**, which will correspond to an epoch when you forward and backwards in it.

You can also **zoom in** on it, using a value greater than one, or to decrease it by using a value lower than one.

<p align="center">
     <img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/zoom.png" width="1000" title="hover text">
</p>

You can also choose to watch **only some locations**.

In this case, the toolbox will open an interface where you can select the wished locations, and to select more than one locations you have to have the _CTRL_ key pressed, or you can select more contiguous locations by click on the first with the mouse or your pad and on the last having the _Shift_ key (⇧) pressed on your keyboard.

<p align="center">
     <span style="color:white"></span><img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/locs_select.png" width="700" title="hover text">
</p>

## <span style="color:blue"></span>

You can choose to [**filter**](https://github.com/smlacava/Athena/wiki/Filter) your signal through a bandpass filter, and so decide if you want to see the filtered or the non-filtered signal.

<p align="center">
     <img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/filter.png" width="1000" title="hover text">
</p>

You can always change the cut frequencies and, when you switch from a subject to another one, the cut frequency remain stored to allow you to filter each signal using the same parameters.

## <span style="color:blue"></span>

Moreover, in this interface you have the possibility to **re-reference** your signal.

<p align="center">
     <img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/referencing.png" width="1000" title="hover text">
</p>

You can choose to select a location as reference and, inthis case, _Athena_ subtracts the time series value to the time series of each location, computing it for each sample.

You can also choose to use as reference the average related to some locations, by selecting the wished locations, and the overall average, by selecting the last element of the list, named "Average".

<p align="center">
     <img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/ref_select.png" width="1000" title="hover text">
</p>

## <span style="color:blue"></span>

Once the visual inspection is finished, you can extract and **save** a segment of the signal, choosing the starting time and the amount of time to save.

The interface will show you the initial instant of time and the final one through a black and a red vertical line, respectively, to facilitate you.

<p align="center">
     <img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/segment.png" width="1000" title="hover text">
</p>

Furthermore, the saved locations will be the only ones showed, so a possibility is to extract the recordings relative to the only "good" locations and take advantage of the _automatic locations recognizer_ used in the preprocessing phase of _Athena_, to use only the common locations during the study.

Notice that you can both save the filtered and the nonfiltered signal: the saved time series is the one showed (so, you can use the _filtered/nonfiltered switch button_ to select it.


## <span style="color:blue"></span>

Normally, Athena is able to read the necessary information, such as **sampling frequency** and **locations** relative to each record, automatically from the file of each signal.

If some of them are not inside the data file, you can always set them through the respective buttons in the toolbar. 

In particular, for the locations list an external file will be required, while for the sampling frequency just enter its value.

<p align="center">
     <img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/info.png" width="1000" title="hover text">
</p>

Finally, if you need some information can always use the **help button**, which will open this wiki in a web browser.

<p align="center">
     <img src="https://github.com/smlacava/Athena/blob/master/docs/display_mode/help.png" width="1000" title="hover text">
</p>

##

This mode also allows to use some speech commands by pressing the spacebar (you can find the list of commands in the [speech command page](https://github.com/smlacava/Athena/wiki/Speech-commands) of the wiki).

Some shortcuts are also provided by this interface, listed in the [related page of the wiki](https://github.com/smlacava/Athena/wiki/Shortcut-commands).

## <span style="color:blue"></span>

When you have finished analyzing visually and extracting segments of signals, you can immediately start to perform a study with the pipeline offered by _Athena_, or perhaps continue the visual analysis in the frequency domain.

So go back to the [**initial interface**](https://github.com/smlacava/Athena/wiki/Athena) and start your study right away!