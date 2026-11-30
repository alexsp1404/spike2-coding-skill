# Common Spike2 Script Patterns

Extracted from real example scripts in the Closed_loop_MB project.

## 1. Complete Script Template with Toolbar UI

```spike2
'$ScriptName|Description
'===============================================================================
' Copyright © Cambridge Electronic Design. Year.
' Author: Name
' Requirements: Spike2 vX.XX or higher
' Health Warning: Work in progress, offered without guarantees.
' Keywords: keyword1, keyword2
'===============================================================================

'----- OVERVIEW -----
' Description of what the script does.

'----- USER GUIDE -----
' Instructions for users.

'----- CONSTANTS & GLOBALS -----
const on%:=1, off%:=0;
const key$ := "MyScript";           ' Registry key for preferences
var tvh%, resultvh%;                ' View handles
var param1:=1.0, param2%:=100;      ' Parameters with defaults
var srcChan%;                       ' Source channel

'----- MAIN ENTRY POINT -----
Profile(key$, "param1", 1.0, param1);  ' Load saved preferences
Profile(key$, "param2", 100, param2%);
HideApps();                           ' Hide standard toolbars
DoMainToolbar();                      ' Create script toolbar
RestoreApps();                        ' Restore on exit
halt;                                 ' Stop - toolbar callbacks run the show

'----- TOOLBAR SETUP -----
proc DoMainToolbar()
ToolbarClear();
ToolbarSet(0, "Idle", IdleFunc%);
ToolbarSet(1, "&Quit", QuitFunc%);
ToolbarSet(3, "&Setup", SetupFunc%);
ToolbarSet(5, "&Process", ProcessFunc%);
ToolbarSet(7, "&Help", HelpFunc%);
Toolbar("Script Description", 511);   ' 511 = all toolbar features
end;

'----- IDLE FUNCTION (runs continuously) -----
func IdleFunc%()
' Enable/disable buttons based on state
var hasTimeView% := (ViewKind(tvh%) = 0);
ToolbarEnable(3, hasTimeView%);       ' Setup needs time view
ToolbarEnable(5, hasTimeView% and (srcChan% > 0));  ' Process needs channel
return 1;                             ' Return 1 = keep toolbar active
end;

'----- QUIT FUNCTION -----
func QuitFunc%()
' Cleanup: close result views, save preferences
if ViewKind(resultvh%) = 4 then
    View(resultvh%);
    FileClose(0, -1);
endif;
Profile(key$, "param1", param1);      ' Save preferences
Profile(key$, "param2", param2%);
return 0;                             ' Return 0 = close toolbar
end;

'----- SETUP DIALOG -----
func SetupFunc%()
var ok%;
repeat
    DlgCreate("Setup", 100, 100, 60);     ' x, y, width
    DlgAllow(511, SetupIdle%, SetupChange%); ' Optional idle/change callbacks
    
    ' Channel selector: visible Event, Marker, WaveMark, RealMark
    DlgChan(1, "Source channel", 2+8+16+64+2048);
    
    DlgReal(2, "Threshold (Hz)", 0.1, 1000.0, 0, 0, 1);  ' min, max, x, y, decimals
    DlgInteger(3, "Minimum events", 1, 10000, 0, 2, 1);
    
    ok% := DlgShow(srcChan%, param1, param2%);
    if ok% = 1 then
        ' Validate selection
        if srcChan% <= 0 then
            Message("Please select a valid channel");
        else
            ProcessFunc%();  ' Auto-process on OK
        endif;
    endif;
until ok% = 0;
return 1;
end;

' Optional: dialog idle function (updates dynamic fields)
func SetupIdle%(item%)
if item% = 2 then
    ' Update calculated field when param1 changes
    DlgValue$(4, Print$("Range: %.1f - %.1f Hz", param1, param1*param2%));
endif;
return 1;
end;

' Optional: dialog change function (validates input)
func SetupChange%(item%)
if item% = 2 and DlgValue(2) <= 0 then
    DlgEnable(1, off%);  ' Disable OK if invalid
else
    DlgEnable(1, on%);
endif;
return 1;
end;

'----- MAIN PROCESSING -----
func ProcessFunc%()
var n%, ra[], hist%[], left%, right%;
var resTitle$, resUnits$;

View(tvh%);
n% := Count(srcChan%, Cursor(1), Cursor(2));
if n% = 0 then
    Message("No events in selected time range");
    return 0;
endif;

' Read event times into array
var ra[n%];
ChanData(srcChan%, ra[], Cursor(1), Cursor(2));

' Convert to intervals (differences)
ArrDiff(ra[]);                    ' ra[0] unchanged, ra[i] = time[i] - time[i-1]

' Convert intervals to instantaneous frequency (Hz)
ArrDivR(ra[], 1.0);               ' 1/interval = frequency

' Create histogram
resTitle$ := Print$("IF Hist: %s Ch%d", FileName$(3)+FileName$(4), srcChan%);
resultvh% := SetINTH(0, 100, 1.0, 0, resTitle$, "Hz", "Count");  ' bins, binSize, offset
' Or use SetResult for custom:
' resultvh% := SetResult(100, 1.0, 0, resTitle$, "Hz", "(n)", "I.Freq.");

ArrHist(hist%[], ra[], 0, 1.0, left%, right%);  ' Bin data
ArrConst([], hist%[]);            ' Copy to result view channel 1

ChanComment$(1, Print$("%d events (left:%d right:%d)", n%, left%, right%));
Optimise();                       ' Auto-scale
Window(0, 0, 80, 60);             ' Position window
FrontView(resultvh%);             ' Bring to front

View(tvh%);                       ' Return to time view
return 1;
end;

'----- HELP/GUIDE DISPLAY -----
var guidevh%;
func HelpFunc%()
var vh%, ok%, sline%, eline%, vis%;
vh% := View();
if ViewKind(guidevh%) = 1 then
    View(guidevh%);
    vis% := WindowVisible();
    docase
    case vis%=0 or vis%=2 then WindowVisible(1); FrontView(guidevh%);
    case vis%=3 then Window(0,0,100,70); WindowVisible(1); FrontView(guidevh%);
    case WindowVisible(1) then WindowVisible(2);
    endcase;
else
    View(App(3));  ' This script
    MoveTo(0,0);
    ok% := EditFind("OVERVIEW", 1, 1);
    if ok% then sline% := MoveBy(1); else return 1; endif;
    ok% := EditFind("'**xx**", 1, 1);
    if ok% then eline% := MoveBy(1); else return 1; endif;
    MoveTo(0,0,sline%);
    MoveTo(1,0,eline%);
    EditCopy();
    guidevh% := FileNew(1, 0);
    WindowTitle$("USER GUIDE");
    EditPaste();
    ' Remove comment markers
    repeat ok% := EditFind("'", 1); if ok% then EditCut(); endif; until ok%=0;
    Window(0,0,100,70);
    FrontView(guidevh%);
endif;
View(vh%);
return 1;
end;

'**xx**  ' End marker for guide extraction
```

## 2. Channel Type Filters for DlgChan

```spike2
' Common filter combinations:
const FILTER_WAVEFORM   := 1;      ' Waveform
const FILTER_EVENT      := 2;      ' Event
const FILTER_LEVEL      := 4;      ' Level
const FILTER_MARKER     := 8;      ' Marker
const FILTER_WAVEMARK   := 16;     ' WaveMark
const FILTER_REALMARK   := 32;     ' RealMark
const FILTER_REALWAVE   := 64;     ' RealWave
const FILTER_TEXTMARK   := 128;    ' TextMark
const FILTER_VISIBLE    := 65536;  ' Only visible channels
const FILTER_SELECTED   := 131072; ' Only selected channels
const FILTER_MEMORY     := 4096;   ' Memory channels
const FILTER_DISK       := 8192;   ' Disk channels
const FILTER_NO_DUP     := 16384;  ' No duplicates
const FILTER_NONE_OK    := 262144; ' Allow "None" selection

' Example: Visible event-like channels
DlgChan(1, "Prompt", FILTER_EVENT+FILTER_MARKER+FILTER_WAVEMARK+FILTER_REALMARK+FILTER_VISIBLE);

' Example: All visible channels except waveform
DlgChan(1, "Prompt", FILTER_EVENT+FILTER_LEVEL+FILTER_MARKER+FILTER_WAVEMARK+FILTER_REALMARK+FILTER_REALWAVE+FILTER_TEXTMARK+FILTER_VISIBLE);
```

## 3. Memory Channel Operations

```spike2
' Create memory channels
var memEvent%   := MemChan(3);    ' Event channel (type 3)
var memLevel%   := MemChan(4);    ' Level channel (type 4)
var memRealMark%:= MemChan(7, 4); ' RealMark with 4 reals per item (type 7)

' Import data from another channel
MemImport(memEvent%, srcChan%, startTime, endTime);

' Add items programmatically
MemSetItem(memEvent%, 0, eventTime);                    ' Event
MemSetItem(memLevel%, 0, startTime, 1);                 ' Level on
MemSetItem(memLevel%, 0, endTime, 0);                   ' Level off
MemSetItem(memRealMark%, 0, time, code%[], realVals[]); ' RealMark

' Save to permanent disk channel
var diskChan%;
ChanList(freeList%[], 128);       ' Find free disk channels
diskChan% := freeList%[1];
MemSave(memEvent%, diskChan%, 3); ' Type 3 = event
ChanTitle$(diskChan%, "Processed Events");

' Clean up
ChanDelete(memEvent%);
```

## 4. Cursor-Based Time Range Selection

```spike2
proc SetupCursors(nCursors%, startTime, endTime)
var i%;
CursorVisible(0, 0);              ' Hide cursor 0
' Delete extra cursors
repeat
    i% := CursorDelete(3);        ' Delete cursors 3-9
until i% = 0;

for i% := 1 to nCursors% do
    if CursorExists(i%) then
        CursorActive(i%, 0);      ' Static mode
        CursorVisible(i%, 1);     ' Show
    else
        ' Evenly spaced default positions
        CursorNew(startTime + (endTime-startTime)*i%/(nCursors%+1), i%);
    endif;
next;
CursorRenumber();

if nCursors% = 2 then
    CursorLabel(4, 1, "(%.3fs)"); ' Time format with 3 decimals
    CursorLabelPos(1, 2);         ' Above cursor
    CursorLabel(4, 2, "(%.3fs)");
    CursorLabelPos(2, 4);         ' Below cursor
endif;
return;
end;

' Interactive cursor positioning
Interact("Drag cursors to select range. Press OK when done.", 511, 0, "OK|0x0d");
startTime := Cursor(1);
endTime   := Cursor(2);
```

## 5. Result View as Array Operations

```spike2
' Create result view
var resVh% := SetINTH(chan%, 100, 0.01, 0);  ' 100 bins, 10ms, offset 0
Process(0, Maxtime(), 0, 1);                  ' Fill with data

' Access as array (channel 1, all bins)
var data[100];
ArrConst(data[], View(resVh%, 1).[]);         ' Copy all bins to array

' Access subset (bins 10-29)
var subset[20];
ArrConst(subset[], View(resVh%, 1).[10:20]);

' Modify result view data directly
View(resVh%, 1).[5] := 100;                   ' Set bin 5 to 100
View(resVh%, 1).[0:10] := data[0:10];         ' Copy first 10 bins

' Get bin info
var binWidth := Binsize();                    ' X increment per bin
var xValue   := BinToX(binIndex);             ' Bin index -> X value
var binIndex := XToBin(xValue);               ' X value -> bin index

' Result view properties
var nBins    := Maxtime();                    ' Number of bins (in result view)
var xStart   := XLow();                       ' Displayed start bin
var xEnd     := XHigh();                      ' Displayed end bin
```

## 6. Array Arithmetic for Signal Processing

```spike2
' Read waveform data
var wave[1000];
ChanData(chan%, wave[], startTime, endTime);  ' Fills with waveform values

' Rectify
ArrMul(wave[], wave[]);        ' Square
ArrSqrt(wave[]);               ' Square root = absolute value

' Smooth with moving average (FIR filter)
var coeffs[5] := {0.2, 0.2, 0.2, 0.2, 0.2};
ArrFilt(wave[], coeffs[]);

' Differentiate
ArrDiff(wave[]);               ' Differences between adjacent points

' Statistics
var mean, sd;
ArrSum(wave[], mean, sd);

' Normalize
ArrSub(wave[], mean);          ' Subtract mean
ArrDiv(wave[], sd);            ' Divide by SD

' FFT
var fftReal[512], fftImag[512];
ArrConst(fftReal[], wave[0:512]);
ArrFFT(fftReal[], 1);          ' Mode 1 = forward FFT
' Result in fftReal[] (real) and fftImag[] (imaginary)
' Power spectrum:
ArrMul(fftReal[], fftReal[]);
ArrMul(fftImag[], fftImag[]);
ArrAdd(fftReal[], fftImag[]);  ' Power = real² + imag²
```

## 7. Digital Filtering

```spike2
' Design FIR bandpass filter
var coeffs[101];
FIRMake(coeffs[], 3, 0.5, 40.0, 60, 1000);  ' Type 3=bandpass, 0.5-40Hz, 60dB atten, 1kHz sample rate

' Apply to waveform channel (creates channel process)
FiltApply(chan%, coeffs[]);

' Or apply to array
ArrFilt(destWave[], coeffs[]);

' IIR filters (simpler, recursive)
IIRbp(chan%, 0.5, 40.0, 4);    ' 4th order bandpass 0.5-40Hz
IIRnotch(chan%, 50.0, 2);      ' 50Hz notch, 2nd order
```

## 8. File I/O for Results

```spike2
' Write formatted text file
var fileH% := FileOpen("results.txt", 8, 0, "Save results as");  ' Mode 8 = write text
if fileH% > 0 then
    Print("Time\tValue\n");
    var i%;
    for i% := 0 to Len(data[])-1 do
        Print("%.4f\t%.4f\n", i%*binWidth, data[i%]);
    next;
    FileClose(fileH%);
endif;

' Read text file
var fileH% := FileOpen("data.txt", 9, 0);  ' Mode 9 = read text
if fileH% > 0 then
    var val;
    repeat
        Read(val);
        ' Process val
    until val < 0;  ' Or check EOF differently
    FileClose(fileH%);
endif;

' Binary I/O (faster for large data)
var fileH% := FileOpen("data.bin", 10, 0);  ' Mode 10 = binary write
BWrite(fileH%, data[]);                     ' Write entire array
FileClose(fileH%);

fileH% := FileOpen("data.bin", 11, 0);      ' Mode 11 = binary read
BRead(fileH%, data[]);                      ' Read into array
FileClose(fileH%);
```

## 9. Error Handling Pattern

```spike2
func SafeOperation%()
var result%;
' Operation that might fail
result% := SomeFunction();
if result% < 0 then
    Message("Error: %s", Error$(result%));
    return 0;
endif;
return 1;
end;

' Validate preconditions
func ValidateSetup%()
if ViewKind(tvh%) <> 0 then
    Message("No time view open");
    return 0;
endif;
if srcChan% <= 0 then
    Message("No source channel selected");
    return 0;
endif;
if ChanKind(srcChan%) < 2 or ChanKind(srcChan%) > 5 then
    Message("Channel must be Event, Marker, WaveMark, or RealMark");
    return 0;
endif;
return 1;
end;
```

## 10. Progress Indication for Long Operations

```spike2
proc ShowProgress(percent%, message$)
ToolbarText(Print$("%s (%d%%)", message$, percent%));
Yield(10);  ' Allow UI to update
end;

' In a loop:
var total% := 1000;
var i%;
for i% := 1 to total% do
    ' ... do work ...
    if i% mod 50 = 0 then
        ShowProgress(i%*100/total%, "Processing");
    endif;
next;
ToolbarText("Ready");
```

## 11. Multi-File Batch Processing

```spike2
func BatchProcess%()
var fileList$[];
var nFiles%, i%, fh%;
FileList(FilePath$(), fileList$[], "*.smr");
nFiles% := Len(fileList$[]);

for i% := 0 to nFiles%-1 do
    fh% := FileOpen(FilePath$() + fileList$[i%], 0, 3);  ' Single window
    if fh% > 0 then
        tvh% := fh%;
        if ValidateSetup%() then
            ProcessFunc%();
            ' Save results...
        endif;
        FileClose(0, -1);  ' Close without query
    endif;
next;
return 1;
end;
```

## 12. Registry/Preferences Storage

```spike2
' Save settings
Profile(key$, "windowPos", Print$("%d,%d", winX%, winY%));
Profile(key$, "param1", param1);
Profile(key$, "param2", param2%);
Profile(key$, "channel", srcChan%);

' Load settings (with defaults)
var pos$;
Profile(key$, "windowPos", "0,0", pos$);
ReadStr(pos$, winX%, winY%);
Profile(key$, "param1", 1.0, param1);
Profile(key$, "param2", 100, param2%);
Profile(key$, "channel", 1, srcChan%);
```

## 13. Keyboard Shortcuts / Hotkeys

```spike2
' In toolbar: hotkey shown with & prefix or in tooltips
ToolbarSet(1, "&Quit", QuitFunc%);        ' Alt+Q
ToolbarSet(3, "Set&up", SetupFunc%);      ' Alt+U
ToolbarSet(5, "Proc&ess", ProcessFunc%);  ' Alt+E

' In dialog buttons:
DlgButton(1, "O&K", OKFunc%);             ' Alt+K
DlgButton(0, "&Cancel", CancelFunc%);     ' Alt+C

' Interact toolbar buttons:
Interact("Prompt", 511, 0, "&Accept|0x0d", "&Skip");  ' Enter=Accept, Alt+S=Skip

' Function key handling in idle:
func IdleFunc%()
if Inkey() = 112 then  ' F1 key
    HelpFunc%();
endif;
return 1;
end;
```

## 14. Version Compatibility Checks

```spike2
' Check Spike2 version (App(-1) returns version*100)
if App(-1) < 800 then
    Message("This script requires Spike2 v8.00 or higher");
    halt;
endif;

' Check for specific features
var hasGridView% := (App(-1) >= 900);  ' Grid views added in v9
```

---

## Pattern Summary

| Task | Key Functions |
|------|---------------|
| Create toolbar UI | `ToolbarClear`, `ToolbarSet`, `Toolbar`, `ToolbarEnable` |
| User dialogs | `DlgCreate`, `DlgChan`, `DlgReal`, `DlgShow` |
| File operations | `FileOpen`, `FileClose`, `FileSaveAs`, `Print` |
| Channel ops | `ChanList`, `ChanData`, `Count`, `MemChan`, `MemImport` |
| Event analysis | `NextTime`, `LastTime`, `ArrDiff`, `SetINTH`, `Process` |
| Signal processing | `ArrFilt`, `FIRMake`, `IIRbp`, `ArrFFT` |
| Result views | `SetINTH`, `SetResult`, `View().[]`, `ArrHist` |
| Cursors | `CursorNew`, `Cursor`, `Interact`, `CursorLabel` |
| Preferences | `Profile` |
| Timing | `Seconds`, `Yield` |
| Debug | `PrintLog`, `Debug`, `Message` |