There have been many versions of the ISIS moderator component over the years and some of the 'early virtual moderator' components had various problems such as time offsets and difficulties dealing with super mirror guides. This page is not going to dwell on previous versions but just show the latest version which we believe to be correct. Importantly it will show you how to use this component correctly. 

If you don't have the latest version please download [ViewModISISver1.comp](https://www.dropbox.com/s/olhzq8kn5jopuui/ViewModISISver1.comp?dl=0)

Correct example of its use;

COMPONENT Source =   ViewModISISver1(Face="msMerlin_160.mcstas", E0 = E_min, E1 = E_max, tally=8.4, modPosition=0, modXsize=0.12, modZsize = 0.12,  xw = 0.094, yh = 0.094, dist = 1.6)

* INPUT PARAMETERS:
 *
 * Face:   (word)  filename of the moderator face you are using
 * E0:       (meV) Lower edge of energy distribution
 * E1:       (meV) Upper edge of energy distribution
 * tally:    (m)   Distance from shutter face to point tally in full simulation (leave as 8.4m)
 * modPosition:    Leave this as 0 (defines moderator at true moderator position)
 * modXsize: (m)   Moderator width
 * modZsize: (m)   Moderator height
 * xw:       (m)   Width of focusing rectangle
 * yh:       (m)   Height of focusing rectangle
 * dist:     (m)   Distance from source surface to the focusing rectangle