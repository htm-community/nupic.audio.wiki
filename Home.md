# Welcome to the nupic.audio wiki!

This repository contains projects that investigate online learning of audio streaming data, taking advantage of NuPIC's hierarchical temporal memory (HTM). At the time of writing two main areas are being looked into; Audio Scene Analysis tasks, and Encoding and temporal dependencies in sequence learning.

From Porr and Wörgötter's (2005) review entitled "Temporal Sequence Learning, Prediction, and Control - A Review of different models and their relation to biological mechanisms" [**1**], section 6.3 "The Time-gap problem" outlines issues relating to 'bridging the gap between the time-scales of correlation based synaptic plasticity and those of behavioral learning'. Further investigation is required to determine whether aspects of spike-timing dependent plasticity (STDP) is required in a HTM network (LTP and LTD shadowing). Recent work from Wang X.J. and co. (2014) [**2**] expands this to include learning of neuronal category representations.

The use of sparse coding is gaining traction in more fields. The use of alternative space-time transforms has also evolved. Taken together, sparse encoding has lead to successful applications, such as the MPEG 2/4 Advanced Audio Codec (i.e. MPEG-1 Layer III) and Wavelet image compression. Numerous papers outline sparse encoding strategies for audio and music, for example [**3**][**4**][**5**][**6**].

## Repositories of interest

- Numenta's [nupic.critic](https://github.com/numenta/nupic.critic) Audio streaming
- [NuMozart](https://github.com/passiweinberger/NuMozart) Digital (MIDI) streaming
- Incomplete hackathon for [Musenta](https://github.com/jinpan/Musenta)

## Areas for investigation

- Echo location and spatial positioning [**7**]
- IC processing (differing STRFs) [**8**]
- Stream splitting and following
- 'What' and 'Where'
- Cochleotopic mapping
- Cortical pathways and projections

## References

**1** Temporal Sequence Learning, Prediction, and Control - A Review of different models and their relation to biological mechanisms  
_Wörgötter, F. and Porr, B._ (2005)  
http://www.berndporr.me.uk/tsl_woe_porr_nc2004/tsl_woe_porr_nc2004.pdf   

**2** Choice-correlated activity fluctuations underlie learning of neuronal category representation  
_Engel TA, Chaisangmongkon W, Freedman DJ , Wang X-J_ (2015)  
Nature Communications 6: 6454. doi:10.1038/ncomms7454  
http://www.cns.nyu.edu/wanglab/publications/

**3** Sparse representations in audio and music: from coding to source separation  
_M. D. Plumbley, T. Blumensath, L. Daudet, R. Gribonval, and M. E. Davies_ (2010)  
https://scholar.google.co.uk/citations?view_op=view_citation&hl=en&user=28TCymYAAAAJ&citation_for_view=28TCymYAAAAJ:Zph67rFs4hoC

**4** Sparse time-frequency representations  
_T.J. Gardner, and M.O. Magnasco_ (2006)  
http://www.pnas.org/content/103/16/6094.short

**5** Sparse and Shift-Invariant Representations of Music & Sparse Representations of Polyphonic Music  
_T. Blumensath, and M. E. Davies_ (2010)  
http://users.fmrib.ox.ac.uk/~tblumens/publications.html

**6** On the use of sparse time-relative auditory codes for music  
_PA Manzagol, T Bertin-Mahieux, D Eck_ (2008)  
https://scholar.google.co.uk/scholar?q=On+the+use+of+sparse+time-relative+auditory+codes+for+music&hl=en&as_sdt=0&as_vis=1&oi=scholart&sa=X&ei=RG0iVYSfCJH5aryZgrAB&ved=0CB4QgQMwAA

**7** Reorganization of the cochleotopic map in the bat's auditory system by inhibition  
_Zhongju Xiao and Nobuo Suga_ doi:10.1073/pnas.242606699 (2002)  
http://www.pnas.org/content/99/24/15743.full

**8** Figure 4: STRFs at different levels of the auditory system. (from 'Neural processing of natural sounds')  
_Frédéric E. Theunissen	& Julie E. Elie_ doi:10.1038/nrn3731 (2014)  
http://www.nature.com/nrn/journal/v15/n6/fig_tab/nrn3731_F4.html
