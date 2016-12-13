This is some kind of code review of project [Capo_multifiles](https://github.com/lysuhin/Capo_multifiles)

## To all files
It would be easier to understand what's happening there, if there were more comments.:) 

## file [detection.h](https://github.com/lysuhin/Capo_multifiles/blob/master/detection.h)

### Lines 186, 193:
May be don't print it every time, but collect somewhere and print if needed?

### Lines [72](https://github.com/lysuhin/Capo_multifiles/blob/master/detection.h#L72), 
[93](https://github.com/lysuhin/Capo_multifiles/blob/master/detection.h#L93), [113](https://github.com/lysuhin/Capo_multifiles/blob/master/detection.h#L113), [139](https://github.com/lysuhin/Capo_multifiles/blob/master/detection.h#L139), [145](https://github.com/lysuhin/Capo_multifiles/blob/master/detection.h#L145):

Some functions can be private due to logic or, may be, put them ins, as far as I understand. 

May be save only train() and detect(), others are out of interface? It would increase readibility.

## file [perivascular.h](https://github.com/lysuhin/Capo_multifiles/blob/master/perivascular.h)

### Line [39](https://github.com/lysuhin/Capo_multifiles/blob/master/perivascular.h#L39)

The same. This function could be private.

Nothing more can add.

