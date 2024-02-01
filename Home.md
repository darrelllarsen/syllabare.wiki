## Overview 

This module provides support for conducting regular expression searches
and substitutions over mapped text. When the user provides a mapping
from one set of representations (REP1) to another (REP2), the input 
string is mapped from REP1 onto REP2. The regular expression operation 
is carried out over REP2. In the case of searches, the results are 
mapped back to their position in REP1 and returned as a Syllabare_Match
object, or as the relevant substrings, depending on the return type of
the underlying re function. In the case of substitutions, substituted 
portions are mapped back to characters available in REP1, when possible.
Syllabare_Match objects are designed to behave like re.Match objects, 
with a few additional attributes.  As such, the output of this library                                   
may usually be handled in the same manner as the output of the standard 
re library.

## Boundaries

By default, syllabare does NOT track boundaries between input 
characters from REP1. Depending on the mapping, this may lead to
unexpected results. In such cases, the use of boundaries can provide
more control over the searches, at the expense of requiring slightly 
more complicated regular expression patterns. To use boundaries, pass in
`boundaries=True` to any function, indicate the boundary delimiter with
the `delimiter` keyword argument (';' by default), and then include the
delimiter in search pattern and/or replacement argument. The delimiter
should not be included in the input string, as it will be added
automatically. Note that when the search string contains characters not 
in REP1, delimiters are only added around characters present in REP1.
