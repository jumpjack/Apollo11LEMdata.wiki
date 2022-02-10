In january 2021 the [VirtualAGC](https://github.com/virtualagc/virtualagc) team discovered a precious, ancient document: the printing of telemetries sent by the onboard computer (Guidance Computer) of the Lunar Module 5 ("LGC", LM Guidance Computer), the descent stage of Apollo 11. Its title is ["Apollo 11 LM-5 computer words"](https://www.ibiblio.org/apollo/Documents/apollo_11_computer_words.pdf), and is made of 71 pages, structured as follows:

- 1-10: Registers (102:31:25 - 102:48:09)
- 11: ALPHAR, ALPHAQ, CSMMASS, LMMASS  (102:45:01 - 102:46:45)
- 12-13: TLRRNG, LRRNG DP, CDUYLRR, CDUZLRR, ????  (102:38:09 - 102:46:33)
- 14: TTF/8, DELTAH, LSVECX, LSVECY, LSVECZ, LSPOSX, LSPOSY, LSPOSZ (102:17:49 - 102:39:19)
- 15-23: TLAND, DDPSTHR, VTHACCEL, TTOGO, CMDECA (102:32:27 - 102:48:37)
- 24-30: FAILREG 0,1,2 , RSBBQ 0,1  , CADRFLSH 0,1,2  (102:36:09 - 102:46:13)
- 31-33: Channels 30-33 (102:17:17 - 102:49:20)
- 34-42: Channels 11-14 (102:17:17 - 102:49:20)
- 43: Flagwords 0-3 (102:17:17 - 102:49:20)
- 44:45: Flagwords 4-7 (102:17:17 - 102:49:20) 
- 46: DAPTAB+11d, IMODES30, IMODES33, RADMODES (102:17:17 -102:18:58)
- 47-48: Flagwords 8-11  (102:17:17 - 102:49:20)
- 49-51: DAPBOOLS   (102:17:17 - 102:49:20)
- 52-69: CDUX, CDUDX, CDUY, CDUDY, CDUZ, CDUDZ, RRCDUS, RRCDUT  (~102:30:00 - 102:45:48)
- 70,71: Channels 30-33 (102:17:18.070 - 102:38:58.070)

Following image shows the coverage of each group of telemetries: almost everyone covers the landing (vertical green bar), but telemetriese on page 14 and on page 46; pages 70-71 apparently contain same telemetries of pages 31-33 (channels 30-33):

![](https://github.com/jumpjack/Apollo11LEMdata/blob/master/apollo-telemetries-coverage.png)
