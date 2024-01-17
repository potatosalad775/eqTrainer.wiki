# Understanding Frequency

![freq_low](https://github.com/potatosalad775/eqTrainer/assets/7566778/71042ebf-39ed-4ec7-bf9a-b539449d2fbb)

< Slow Vibration, Low Frequency, Low Pitch Sound >

![freq_high](https://github.com/potatosalad775/eqTrainer/assets/7566778/d817cc44-cdff-492c-aded-7d7cd0cbeb52)

< Fast Vibration, High Frequency, High Pitch Sound >

## Frequency is the number of vibrations

People hear sound by sensing vibrations in the air with their eardrums. The pitch of the sound is determined solely by the speed of the vibrations. 

a lower frequency (slower vibration) produces a lower pitch, and a higher frequency (faster vibration) produces a higher pitch.

![fr_chart](https://github.com/potatosalad775/eqTrainer/assets/7566778/0f9c8611-75f8-478f-84e5-033c71ee4a2b)

The popular picture above gives a good idea of the frequency range in which each instrument sounds.

The human audible frequency range is between 20 Hz and 20 kHz (20000 Hz), and we can divide this range into bass, mid-range and treble.

Individuals may have different opinions on how to divide the frequency range to distinguish the sound, but here's a rough guide.

* 20Hz ~ 80Hz : Sub-bass
* 80Hz ~ 200Hz : Mid-bass
* 200Hz ~ 800Hz : Lower-Midrange
* 800Hz ~ 1.5kHz : Centre-Midrange
* 1.5kHz ~ 5kHz : Upper-Midrange
* 5kHz ~ 10kHz : Treble
* 10kHz+ : Upper-Treble

# Goal of 'eqTrainer'

![howtolisten_capture](https://github.com/potatosalad775/eqTrainer/assets/7566778/9b194751-5354-456b-a41f-702ab2481d68)

'eqTrainer' is heavily inspired by "How To Listen", a hearing skills training program from Harman International - the company that owns JBL, AKG and many other brands.

'eqTrainer' includes 'Band Identification' as one of the training features provided by 'How To Listen'.

'Band Identification' is done by alternately listening to the modulated audio and the original audio.

The user aims to derive exactly which bands have been modulated and how.

# Managing Playlist

'eqTrainer' includes playlist functionality, with an audio editor.

Press the + button at the bottom right of the playlist screen to select a music file. 

The audio natively supported by 'eqTrainer' is mp3, wav, and flac formats. If a file not in those formats is selected, it will be converted to flac format.

![editor_capture](https://github.com/potatosalad775/eqTrainer/assets/7566778/fae05f67-2125-4236-842b-28d9c07ff228)

Once the song has been loaded, you will be in the 'audio editor' screen shown above. 

To cut the audio clip, you can set the start and end points of the audio clip by moving the slider and pressing the 'Set Start Now' or 'Set End Now' button. 

The start and end points of the 'audio clip' you cut will be indicated by an arrow and time. When you are done, press the 'Done' button and the 'audio clip' will be added to the playlist.

# Configuring Session

Each training session consists of alternating between 'modulated sound' and 'original sound' and determining which frequency range has changed.

![graph_capture](https://github.com/potatosalad775/eqTrainer/assets/7566778/fcdaf51e-926e-4ed3-b7dd-314665b2e612)

To make this process easier for the user, 'eqTrainer' provides visualised frequency information via a 'frequency graph' like the one pictured above.

Before starting a training session, users can personalise the difficulty and pace of the session to their preference by adjusting the options on the 'Session Configuration' page.

## Starting Band

The 'Starting Band' determines how many 'center frequencies' for the filter can be applied.

As the number of 'center frequencies' increases, the difficulty increases.

In addition to the increased number of choices presented to the user, the ability to notice subtle sound changes between more neighbouring frequencies is required.

## Gain

'Gain' determines how much the filter modulates the sound source: the higher the 'Gain', the greater the change to the sound, and therefore the session gets easier.

## Q Factor

The 'Q Factor' determines the bandwidth of the filter applied to the sound source: the larger the 'Q Factor', the narrower the range of frequencies the filter affects.

## Filter Type

The 'Filter Type' determines the appearance of the filter applied to the sound source. 

'Peaks' are represented by a raised graph and 'emphasise' certain frequencies of sound. 

'Dips', on the other hand, are represented by a downward-sloping graph, which 'weaken' certain frequencies of sound. 

You can also set it up so that both 'peak' and 'dip' filters appear, as shown in the photo.

## Threshold

The 'threshold' is used as a baseline for adjusting the difficulty based on the user's skill. 

The 'eqTrainer' keeps a record of whether the user has correctly identified the modulated frequency range. 

If the number of times reaches the 'threshold', it self-adjusts the difficulty by increasing or decreasing the number of centre frequencies used in the filter.

# Running a Session

![session_selector_capture](https://github.com/potatosalad775/eqTrainer/assets/7566778/6b47673a-cc8d-479e-907a-118388260833)

Once the session has started, the user can begin training by playing the active sound source from the playlist.

Try alternately pressing the 'Original' and 'Modulated' buttons to capture the subtle changes made to the sound source.

![session_picker_capture](https://github.com/potatosalad775/eqTrainer/assets/7566778/98edf801-f77c-4b69-ae21-4432545bebb5)

You can select the filters applied to the sound source by dragging the 'number selector' on the session screen, or by pressing the buttons placed at the edges.

The graph of the filters you have selected will then be coloured blue. Once you have made your selection, you can submit it by pressing the button with the arrow.

The user will then be informed at the top of the screen whether the graph they selected is correct or not.

![session_appbar_capture](https://github.com/potatosalad775/eqTrainer/assets/7566778/1e5707bf-8533-4719-830f-94da392f3059)

The right side of the session's top bar shows the number of correct and incorrect answers you've given during the session. 

You can end the session by pressing the arrow button on the left side of the top bar or by going back.