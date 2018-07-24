This page covers various approaches and experiments, both failed and successful, done to improve the performance of the Precise models.

# Audio Features

An overview of the various stages the audio goes through before being fed into the network:

### Audio

<sub>`(24000)`</sub>
<sub>`(time)`</sub>

The last 1.5 seconds of audio is captured through the microphone at 16000 samples per second represented in 16 bit integers.

### Frames

<sub>`(29, 1600)`</sub>
<sub>`(time, frame)`</sub>

![frames](https://images2.imgbox.com/30/40/Atkvxohp_o.png)

The audio is split up into 0.1 second chunks, moving right by 0.05 seconds.

### Power Spectrum

<sub>`(29, 257)`</sub>
<sub>`(time, frequency)`</sub>

![power-spectrum](https://images2.imgbox.com/7b/5b/kw4U0tnA_o.png)

### Filterbanks

<sub>`(29, 13)`</sub>
<sub>`(time, filter)`</sub>

![filtered-spectrum](https://images2.imgbox.com/2c/11/EU8xfgLS_o.png)

The frequencies near [13 spots chosen on the mel scale](https://images2.imgbox.com/2b/66/6gIDRA3f_o.png) are averaged to form a condensed representation of the power spectrum. After, the log is taken to reveal more detail. If the log were taken before, the filterbanks would be blurry from summing all the faint frequencies.

### MFCCs

<sub>`(29, 13)`</sub>
<sub>`(time, mfcc)`</sub>

![mfccs](https://images2.imgbox.com/55/06/IFkilmxh_o.png)

The DCT of the filterbanks is taken to make the structure of each spectrum band more machine readable.

## To Scale

![chopped-frames](https://images2.imgbox.com/4a/a5/UhxRT3vg_o.png)
![chopped-power-spectrum](https://images2.imgbox.com/11/83/4IG0DXZT_o.png)
![filterbanked-spectrum](https://images2.imgbox.com/fe/0a/MdMK3s2E_o.png)
![mfccs](https://images2.imgbox.com/ba/70/gWhkMn4K_o.png)

[Click here](https://gist.github.com/MatthewScholefield/c9acfb01e917f30fd1f56f93f2877aa5) to see the real size of audio at each step.