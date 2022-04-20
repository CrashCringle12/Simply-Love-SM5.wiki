# Simply Love for SM5 - Cabby (v4.10.*)
# About
This is information regarding Simply Love v4.10 or the PSU ("Cabby") Fork of Simply Love. The intention of this fork isn't really to divert from upstream Simply Love, but rather to orient this fork to the public cab experience. For that reason, some features are modified, reverted, or hidden by default in order to ensure the best public cab experience. The "Public Cab Experience" is just based off of the PSU Dance Dance Maniac's new and old club member experience on the public cab.
***
## Supported Versions of StepMania
✅ StepMania 5.0.12  <br />
✅ StepMania 5.1-b2 <br />
✅ StepMania 5.1-psu-cabby (Fork)

# Major Differences

## Classic ITG UI
The Density Graph + Tech Analyzer Added in Simply Love v5.0.0 is truly an incredible feature. However, we felt that the feature was a bit overwhelming for newer players. We felt that it also could ward players off from trying new songs out of fear of what is displayed here. In short, this feature sort of removes a lot of the _wonder_ and/or _surprise_ from going into new charts. This was a factor that DDM seemed to want to keep intact. As a result, the Density Graph + Tech Analyzer was moved to **Only** be present in FA+ mode. When in ITG mode the Select Music screen will replicate its now _legacy_ look.
<h3 align="center">ITG</h3>

![](https://i.imgur.com/NLzYOtR.png)
<h3 align="center">FA+</h3>

![](https://i.imgur.com/9hr7kLM.png)

## Screenshot Gallery
Quickly access and view your gallery of screenshots while still in game. I thought this feature might make increase the accessibility of screenshots. Currently on Cabby, if you are using a LocalProfile (Profile stored on the machine), you pretty much can't view your screenshots without additional help.  Even if you have a USB Profile or have access to the machine in question, you still have to manually navigate to your screenshot folder to view screenshots. This feature allows you to view all of your screenshots straight from the game. 

![](https://i.imgur.com/BgUWnPU.png)

The Gallery has its own Timer editable under `MenuTimer Options` in the Operator Menu

## Favorites

You ever wish you could just favorite songs? Cabby has over 16000 songs, so it eventually can be difficult to remember _that one song I played 4 months ago that was kinda fun_. Well now you can save songs to your favorites and quickly scroll through your own makeshift pack of songs

![](https://i.imgur.com/TQznbmx.png)

The feature adds pad codes for favoriting songs on the `Screen Evaluation` after playing a song. These codes are editable in `metrics.ini` but by default **you can favorite a song by performing a spin on your respective pad** (RDLUR or LDRUL) on the Evaluation screen (Screen showing your stage results)
Favorites can be accessed from the Sort Menu as shown below.

![](https://i.imgur.com/nbhZq0G.png)

In order to use favorites you must be on a profile! Favorites can be removed the same way they are added!

**KNOWN ISSUES** If you are playing in TWO-PLAYER mode, you notice that your list of favorites now includes several separators throughout with an incorrect song count. This seems to be a bug with StepMania, and unfortunately was the only way to get this feature to work. It is purely visual and has no effect on your favorites listing or gameplay. Both players should be able to view their respective favorites without issue otherwise.