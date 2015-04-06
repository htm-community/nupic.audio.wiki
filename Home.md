Welcome to the nupic.audio wiki!

This repository contains projects that investigate online learning of audio streaming data using NuPIC hierarchical temporal memory (HTM). At the time of writing two main areas are being looked into; Audio Scene Analysis tasks, and Encoding and temporal dependencies in sequence learning.

From Porr and Worgotter (2005) review entitled "Temporal Sequence Learning, Prediction, and Control - A Review of different models and their relation to biological mechanisms" [1], section 6.3 "The Time-gap problem" outlines issues relating to 'bridging the gap between the time-scales of correlation based synaptic plasticity and those of behavioral learning'. Further investigation is required to determine whether aspects of spike-timing dependent plasticity (STDP) is required in a HTM network (LTP and LTD shadowing). Recent work from Wang X.J. and co. (2014) [2] expands this to include learning of neuronal category representations.

The use of sparse coding is gaining traction in more fields. The use of alternative space-time transforms has also evolved. Taken together, sparse encoding has lead to successful applications, such as the MPEG 2/4 Advanced Audio Codec (i.e. MPEG-1 Layer III) and Wavelet image compression. Numerous papers outline sparse encoding strategies for audio and music, for example [3][4][5][6].

Existing repositories of interest;

- Numenta's [nupic.critic](https://github.com/numenta/nupic.critic) Audio streaming
- [NuMozart](https://github.com/passiweinberger/NuMozart) Digital (MIDI) streaming
- Incomplete hackathon for [Musenta](https://github.com/jinpan/Musenta)

1 Porr and Waogotter (2005) 
Temporal Sequence Learning, Prediction, and Control - A Review of different models and their relation to biological mechanisms  
http://www.berndporr.me.uk/tsl_woe_porr_nc2004/tsl_woe_porr_nc2004.pdf   

2 Engel TA, Chaisangmongkon W, Freedman DJ , Wang X-J (2015)  
Choice-correlated activity fluctuations underlie learning of neuronal category representation  
Nature Communications 6: 6454. doi:10.1038/ncomms7454  
http://www.cns.nyu.edu/wanglab/publications/

3 M. D. Plumbley, T. Blumensath, L. Daudet, R. Gribonval, and M. E. Davies (2010)  
Sparse representations in audio and music: from coding to source separation
https://scholar.google.co.uk/citations?view_op=view_citation&hl=en&user=28TCymYAAAAJ&citation_for_view=28TCymYAAAAJ:Zph67rFs4hoC

4 T.J. Gardner, and M.O. Magnasco (2006)  
Sparse time-frequency representations  
http://www.pnas.org/content/103/16/6094.short

5 T. Blumensath, and M. E. Davies (2010)  
Sparse and Shift-Invariant Representations of Music  
Sparse Representations of Polyphonic Music  
http://users.fmrib.ox.ac.uk/~tblumens/publications.html

6 PA Manzagol, T Bertin-Mahieux, D Eck (2008)  
On the use of sparse time-relative auditory codes for music  
https://scholar.google.co.uk/scholar?q=On+the+use+of+sparse+time-relative+auditory+codes+for+music&hl=en&as_sdt=0&as_vis=1&oi=scholart&sa=X&ei=RG0iVYSfCJH5aryZgrAB&ved=0CB4QgQMwAA
