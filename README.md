
# TANSLATE PCL

This is a DECTPU (Digital Equipment Corporation Text Processing Utility) procedure that takes a setup file containing HP PCL (Hewlett-Packard Printer Command Language) escape codes and translates it into plain text. The main use is if you have printer device control libraries and need to see what the current PCL does.

For example, if you have a setup module named PO_SETUP in SYS$LIBRARY:HPDEVCTL.TLB then use the command LIBRARY/EXTRACT=PO_SETUP/OUT=PO_SETUP.TXT SYS$LIBRARY:HPDEVCTL.TLB.

This will give you a file that looks like this in the EDT editor.

    <ESC>P<ESC>&l1H<ESC>&l2A<ESC>P<ESC>&l0O<ESC>&a9L<ESC>&a85M<ESC>&l6D<ESC>(s73T<ESC>(s12H<ESC>\

Then edit the file with this command. Standard TPU does not display non-printable characters, so it will be unreadable at first.

    edit/tpu/command=translate_pcl.tpu PO_SETUP.TXT

Press CTRL-D and the display will show this.

    {Device Control Sequence}
    {Paper (Media) Source: 1}
    {Page Size: 2}
    {Device Control Sequence}
    {Orientation: 0}
    {Left Margin: 9}
    {Right Margin: 85}
    {Line Spacing: 6}
    {Typeface is: 73}
    {Pitch is: 12}
    {String Terminator}

    [END OF TRANSLATION]



    Buffer : TRANSLATION                   | Write | Insert | Forward
    P&l1H&l2AP&l0O&a9L&a85M&l6D(s73T(s12H\
    [End of file]


    Buffer:PO_SETUP.TXT                    | Write | Insert | Forward


