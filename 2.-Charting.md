# Setting up the chart
## Tempomapping
Once you have all of your files ready, you can start to tempomap the song. Tempomapping is a fairly tedious process but you'll only be tempomapping on songs with odd tempos or live recordings. This is so the chart stays in sync with the audio throughout.<br>
You want to have your song audio start about 2 measures after the MIDI charts, so on bar 3 in the editor. The first 2 measures should be where your count-in starts. You can get a sample from the song itself or use [these samples](https://cdn.discordapp.com/attachments/961395145809465405/1274854661026746471/Count-In_Samples.zip?ex=69cb9f2c&is=69ca4dac&hm=be4149e82f3ce92c45651ee6ebf956950933f08ef47c2d2a415f0a2e8c9c00c9&). Typically it should be a hi-hat hit.<br><br>
Right click on the _top part of your editor_ and _insert a tempo marker_.<br>
<img width="599" height="244" alt="image" src="https://github.com/user-attachments/assets/b7439967-6d15-4767-a931-62a2314298d1" />
<br>Now that you have a marker, a green line should appear, you can _shift-click_ and make a new marker on the fly, adjusting the line will change the tempo.
<img width="781" height="236" alt="image" src="https://github.com/user-attachments/assets/46b76858-1a19-4386-9a60-1b09e42c7590" />
<br>Once you have the chart tempomapped, it's time to work on the basic stuff. Most of these can be done out of order but the next two headers are important, as Encore needs the events placed for the chart to load.
<br>
## [music_start], [music_end], and [end]
In the **EVENTS** track, you want to add these three events, Encore needs all of these for the song to load correctly in-game.<br>
`[music_start]` should be placed near the start of the song. The Rock Band Network guide suggests placing it when the crowd would recognize the song, and begin cheering.<br>
`[music_end]` is the same idea, but when the crowd would begin cheering after you finish your performance.<br>
`[end]` should be placed after all of the notes and events are done, as this end tells the game to go to the results screen.<br>
## song.ini
You want to create a new text document in your chart folder and name it **song.ini**. This is where all the song's metadata lies.<br>
YARG's [INI template](https://github.com/shadowflower64/yarg-examples/blob/main/song.ini/Full%20Example/song.ini) contains every bit of metadata you would ever need with the exception of PAD instruments.<br>
Add the following inside the text file:<br>
`diff_guitar_pad = -1`<br>
`diff_bass_pad = -1`<br>
`diff_drums_pad = -1`<br>
`diff_vocals_pad = -1`<br>
`diff_keys_pad = -1`<br>
All of these are the intensity ratings of the PAD versions of Guitar, Bass, Drums, Vocals, and Keyboard. All of the intensity ratings should go up to 6, or a full Red Ring.<br>
The following are the intensity names used in Rock Band most of the time if that helps get an idea of the rating:<br>
0 Ring/Dot - Warmup<br>
1 Ring/Dot - Apprentice<br>
2 Ring/Dot - Solid<br>
3 Ring/Dot - Moderate<br>
4 Ring/Dot - Challenging<br>
5 Ring/Dot - Nightmare<br>
6 Red Ring/Dot - Impossible