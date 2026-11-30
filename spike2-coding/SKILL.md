---
name: spike2-coding
description: Learn and write Spike2 script language (.s2s) for CED Spike2 data acquisition and analysis software. Use when you need to create, understand, or modify Spike2 scripts for neurophysiology data analysis, automated scoring, signal processing, or experiment automation.
---

# Spike2 Script Language Skill

This skill teaches you how to write Spike2 scripts (.s2s files) for Cambridge Electronic Design's Spike2 software. Based on the official Spike2 manual (v6+) and real-world example scripts from the Closed_loop_MB project.

## Core Concepts

### Script Structure
- **Entry point**: Scripts run from top to bottom; `halt` stops execution
- **Variables**: Must be declared with `var` before use
- **Functions**: `func name() ... end;` (returns value) or `proc name() ... end;` (no return)
- **Comments**: Single quote `'` starts a comment to end of line
- **Include files**: `#include "filename"` or `#include <filename>` for reusable code

### Data Types
| Type | Suffix | Range/Description |
|------|--------|-------------------|
| Real | (none) | 64-bit float, ~10⁻³⁰⁸ to 10³⁰⁸ |
| Integer | `%` | 32-bit signed: -2,147,483,648 to 2,147,483,647 |
| String | `$` | Up to 65,534 characters |

### Arrays
```spike2
var vec[100]           ' 1D vector (indices 0-99)
var mat[10][100]       ' 2D matrix
var arr[2][3][4][5][6] ' Up to 5 dimensions
```
- Subsets: `v[start:size]`, `v[3:9]` = elements 3-11 (9 elements)
- Pass to functions: `func MyFunc(arr[][])` for matrices, `func MyFunc(vec[])` for vectors
- Transpose: `trans(arr)` or `` ` `` operator (e.g., `MatMul(W, M, M`)`)
- Diagonal: `diag(arr)` returns vector of min dimension

### Views and View Handles
- **Views**: Windows Spike2 can manipulate (time, result, XY, text, etc.)
- **View handle**: Integer ID returned by creation functions (`FileOpen`, `SetINTH`, etc.)
- **Current view**: Implicit target for most commands; change with `View(handle)`
- **Special handles**: `App(0)`=application, `App(3)`=running script, `LogHandle()`=log window

---

## Essential Built-in Functions by Category

### File & View Management
| Function | Purpose |
|----------|---------|
| `FileOpen(name$, mode%, flags%)` | Open file, returns view handle |
| `FileClose(handle%, query%)` | Close view(s) |
| `FileSave()`, `FileSaveAs()` | Save views |
| `View(handle%)` | Set/get current view |
| `ViewKind(handle%)` | Get view type (0=time, 1=text, 4=result, 12=XY) |
| `ViewList(array%, type%)` | List view handles matching type |
| `FrontView(handle%)` | Bring view to front |
| `Window(x%, y%, w%, h%)` | Position window |
| `WindowVisible(state%)` | Show/hide/iconise/maximise |

### Channel Operations (Time Views)
| Function | Purpose |
|----------|---------|
| `ChanKind(chan%)` | Get channel type (1=waveform, 2=event, 3=level, 4=marker, 5=WaveMark, 6=RealMark, 7=RealWave, 8=TextMark) |
| `ChanTitle$(chan%)` | Get/set channel title |
| `ChanComment$(chan%)` | Get/set channel comment |
| `ChanShow(chan%)`, `ChanHide(chan%)` | Show/hide channels |
| `ChanSelect(chan%, state%)` | Select/deselect channel |
| `ChanList(array%, filter%)` | List channels matching filter |
| `ChanData(chan%, array[], start, end)` | Read event/waveform times into array |
| `Count(chan%, start, end)` | Count items in time range |
| `NextTime(chan%, time)`, `LastTime(chan%, time)` | Find next/previous event |
| `MaxTime()`, `Maxtime()` | Maximum time in view |
| `MemChan(type%, flags%)` | Create memory channel (3=event, 4=level, 7=RealMark) |
| `MemImport(dest%, src%, start, end)` | Copy data to memory channel |
| `MemSave(memChan%, diskChan%, type%)` | Save memory channel to disk |
| `ChanDelete(chan%)` | Delete channel |

### Result Views (Histograms, PSTH, etc.)
| Function | Purpose |
|----------|---------|
| `SetINTH(chan%, bins%, binSize, offset)` | Create interval histogram view |
| `SetPSTH(chan%, bins%, binSize, preTrig, trigChan%)` | Create peri-stimulus histogram |
| `SetPower(chan%, fftSize%, window%, flags%)` | Create power spectrum |
| `SetResult(bins%, binSize, offset, title$, xUnits$, yUnits$, chTitle$)` | Create custom result view |
| `Process(start, end, flags%, optimise%)` | Process data into result view |
| `Binsize()`, `BinToX(bin%)`, `XToBin(x)` | Bin operations |

### Dialogs & User Interaction
| Function | Purpose |
|----------|---------|
| `DlgCreate(title$, x%, y%, wide%)` | Start dialog definition |
| `DlgChan(item%, prompt$, filter%, x%, y%)` | Channel selector |
| `DlgReal(item%, prompt$, min, max, x%, y%, wide%)` | Real number input |
| `DlgInteger(item%, prompt$, min, max, x%, y%, wide%)` | Integer input |
| `DlgList(item%, prompt$, list$[], nItems%)` | Dropdown list |
| `DlgCheck(item%, prompt$, x%, y%)` | Checkbox |
| `DlgButton(item%, label$, func%, x%, y%)` | Button with callback |
| `DlgText(item$, x%, y%, wide%)` | Static text |
| `DlgGroup(title$, x%, y%, wide%, high%)` | Group box |
| `DlgShow(var1, var2, ...)` | Display dialog, returns 1=OK, 0=Cancel |
| `DlgValue(item%)`, `DlgValue$(item%)` | Get/set dialog field values |
| `DlgEnable(item%, state%)` | Enable/disable field |
| `Message(text$)`, `Query(text$, btn1$, btn2$)` | Simple dialogs |
| `Input(prompt$, default, min, max)` | Numeric input box |
| `Input$(prompt$, default$, maxLen%)` | String input box |
| `Interact(prompt$, flags%, help%, btn1$, btn2$)` | Toolbar interaction |

### Toolbars (Script-Controlled UI)
| Function | Purpose |
|----------|---------|
| `ToolbarClear()` | Remove all buttons |
| `ToolbarSet(index%, label$, func%)` | Add button with callback function |
| `ToolbarEnable(btn%, state%)` | Enable/disable button |
| `ToolbarText(text$)` | Set toolbar message |
| `Toolbar(prompt$, flags%)` | Display toolbar, run idle function |

### Array Arithmetic (High Performance)
| Function | Purpose |
|----------|---------|
| `ArrAdd(dest[], src[]|value)` | Add arrays or constant |
| `ArrConst(dest[], src[]|value)` | Copy array or set constant |
| `ArrDiff(dest[])` | Differentiate (differences) |
| `ArrIntgl(dest[])` | Integrate (inverse of ArrDiff) |
| `ArrMul(dest[], src[]|value)` | Multiply arrays |
| `ArrDiv(dest[], src[]|value)` | Divide array by array/constant |
| `ArrDivR(dest[], src[]|value)` | Divide constant/array by array |
| `ArrSub(dest[], src[]|value)` | Subtract |
| `ArrSubR(dest[], src[]|value)` | Reverse subtract |
| `ArrSum(array[], mean, stdev)` | Sum, mean, standard deviation |
| `ArrDot(array1[], array2[])` | Dot product |
| `ArrSort(array[], optArray[])` | Sort array |
| `ArrFFT(array[], mode%)` | FFT operations |
| `ArrFilt(dest[], coeffs[])` | FIR filter |
| `Len(array[])` | Get array length |

### Math Functions (Work on Arrays Too)
| Function | Purpose |
|----------|---------|
| `Abs(x)`, `Sqrt(x)`, `Exp(x)`, `Ln(x)`, `Log(x)` | Basic math |
| `Sin(x)`, `Cos(x)`, `Tan(x)`, `ATan(x)` | Trigonometric |
| `Sinh(x)`, `Cosh(x)`, `Tanh(x)` | Hyperbolic |
| `Max(a,b,...)`, `Min(a,b,...)` | Extremes |
| `Round(x)`, `Floor(x)`, `Ceil(x)`, `Trunc(x)`, `Frac(x)` | Rounding |
| `Rand()`, `RandNorm()`, `RandExp()` | Random numbers |
| `Pow(x, y)`, `GammaP()`, `LnGamma()` | Advanced |

### String Functions
| Function | Purpose |
|----------|---------|
| `Len(str$)`, `Len(array[])` | Length |
| `Left$(str$, n)`, `Right$(str$, n)`, `Mid$(str$, start, len)` | Substrings |
| `UCase$(str$)`, `LCase$(str$)` | Case conversion |
| `Str$(number)`, `Val(str$)` | Number ↔ string |
| `Print$(format$, ...)` | Formatted string (like sprintf) |
| `ReadStr(str$, var1, var2, ...)` | Parse string |
| `InStr(haystack$, needle$, start%)` | Find substring |
| `Chr$(code%)`, `Asc(str$)` | Char ↔ ASCII |
| `DelStr$(str$, start, len)` | Delete substring |

### File I/O (Text & Binary)
| Function | Purpose |
|----------|---------|
| `FileOpen(name$, mode%, flags%)` | Open text file (mode 8=write, 9=read, 10=append) |
| `Print(format$, ...)` | Formatted output to file |
| `PrintLog(format$, ...)` | Output to Log window |
| `Read(var1, var2, ...)` | Read from text file |
| `BRead(handle%, var1, var2, ...)` | Binary read (64-bit real, 32-bit int, string) |
| `BWrite(handle%, var1, var2, ...)` | Binary write |
| `BSeek(handle%, pos%)` | Seek in binary file |
| `FileClose(handle%)` | Close file |

### Cursors
| Function | Purpose |
|----------|---------|
| `Cursor(num%, position)` | Get/set cursor position |
| `CursorNew(position, num%)` | Create cursor |
| `CursorDelete(num%)` | Delete cursor (-1 = all) |
| `CursorExists(num%)` | Test if cursor exists |
| `CursorActive(num%, mode%)` | Set active cursor mode |
| `CursorSearch(num%, searchType%, ...)` | Trigger active cursor search |
| `CursorLabel(num%, style%, format$)` | Set cursor label |
| `CursorRenumber()` | Renumber in position order |
| `XLow()`, `XHigh()` | Displayed x-axis range |

### Digital Filtering
| Function | Purpose |
|----------|---------|
| `FIRMake(coeffs[], type%, freq1, freq2, atten, sampleRate)` | Generate FIR coefficients |
| `FiltApply(chan%, coeffs[]|filterIndex%)` | Apply filter to waveform channel |
| `ArrFilt(dest[], coeffs[])` | Apply FIR to array |
| `IIRlp()`, `IIRhp()`, `IIRbp()`, `IIRbs()`, `IIRnotch()` | IIR filters |

### Profile & System
| Function | Purpose |
|----------|---------|
| `Profile(key$, item$, default$, result$)` | Registry/preferences access |
| `System()`, `System$()` | System info |
| `Date$(format%)`, `Time$(format%)`, `TimeDate(year%, month%, day%, hour%, min%, sec%)` | Date/time |
| `Error$(code%)` | Error message from code |
| `Seconds()` | Relative time in seconds |
| `Yield(time%)` | Yield CPU, optional delay |

---

## Common Patterns from Example Scripts

### 1. Main Script Structure with Toolbar
```spike2
' Global variables
var tvh%, resultvh%;
var param1:=1.0, param2%:=100;
const key$ := "MyScript";

' Main entry
Profile(key$, "param", 1.0, param1);  ' Load saved params
HideApps();                           ' Hide toolbars
DoToolbar();                          ' Create toolbar
RestoreApps();                        ' Restore on exit
halt;                                 ' Stop here, toolbar runs callbacks

proc DoToolbar()
ToolbarClear();
ToolbarSet(0, "Idle", Idle%);
ToolbarSet(1, "&Quit", Quit%);
ToolbarSet(3, "&Setup", Setup%);
Toolbar("My Script", 511);  ' 511 = all toolbar flags
end;

func Idle%()
' Enable/disable buttons based on state
return 1;  ' Return 1 to keep toolbar active
end;

func Quit%()
return 0;  ' Return 0 to close toolbar
end;
```

### 2. Dialog-Based Parameter Setup
```spike2
func Setup%()
var ok%;
repeat
    DlgCreate("Setup", 100, 100);
    DlgChan(1, "Source channel", 2+8+16+64);  ' Event, marker, wavemark
    DlgReal(2, "Threshold (Hz)", 0.1, 1000.0);
    DlgInteger(3, "Min events", 1, 10000);
    ok% := DlgShow(srcChan%, threshold, minEvents);
    if ok% = 1 then
        DoAnalysis%();
    endif;
until ok% = 0;
return 1;
end;
```

### 3. Processing Events into Histogram
```spike2
func DoAnalysis%()
var n%, ra[], hist%[], left%, right%;
View(tvh%);
n% := Count(srcChan%, Cursor(1), Cursor(2));
if n% = 0 then return 0; endif;

var ra[n%];                    ' Array for event times
ChanData(srcChan%, ra[], Cursor(1), Cursor(2));
ArrDiff(ra[]);                 ' Convert times to intervals
ArrDivR(ra[], 1.0);            ' Convert to frequency (1/interval)

' Create histogram
resultvh% := SetINTH(0, 100, 1.0, 0);  ' 100 bins, 1Hz width
ArrHist(hist%[], ra[], 0, 1.0, left%, right%);
ArrConst([], hist%[]);         ' Copy to result view
Optimise();
return 1;
end;
```

### 4. Memory Channels for Temporary Data
```spike2
var memChan%;
memChan% := MemChan(3);        ' Create memory event channel
MemImport(memChan%, srcChan%, startTime, endTime);
' ... process ...
MemSave(memChan%, diskChan%, 3);  ' Save to disk channel (type 3=event)
ChanDelete(memChan%);          ' Clean up
```

### 5. Cursor-Based Time Range Selection
```spike2
DoCursors(2);                  ' Ensure 2 cursors exist
Cursor(1, startTime);          ' Set cursor positions
Cursor(2, endTime);
CursorLabel(4, 1, "(%.2fs)");  ' Label with time format
CursorLabelPos(1, 2);          ' Position label above cursor
Interact("Drag cursors to select range", 511, 0, "OK|0x0d");
startTime := Cursor(1);
endTime := Cursor(2);
```

### 6. Result View as Array
```spike2
' Access result view data as array
var data[100];
ArrConst(data[], View(resultvh%, 1).[]);  ' Channel 1, all bins
' Or subset:
ArrConst(data[], View(resultvh%, 1).[10:20]);  ' Bins 10-29
```

### 7. User Guide Display (from ug.s2s)
```spike2
func Guide%()
var vh%, ok%, sline%, eline%;
vh% := View();
if ViewKind(guidevh%) = 1 then
    ' Toggle visibility
    View(guidevh%);
    if WindowVisible() = 1 then WindowVisible(2); else WindowVisible(1); endif;
else
    ' Create from script comments
    View(App(3));  ' This script's view
    MoveTo(0,0);
    ok% := EditFind("OVERVIEW", 1, 1);
    sline% := MoveBy(1);
    ok% := EditFind("'**xx**", 1, 1);
    eline% := MoveBy(1);
    MoveTo(0, 0, sline%);
    MoveTo(1, 0, eline%);
    EditCopy();
    guidevh% := FileNew(1, 0);  ' New text window
    WindowTitle$("USER GUIDE");
    EditPaste();
    ' Clean up: remove comment markers
    repeat ok% := EditFind("'", 1); if ok% then EditCut(); endif; until ok% = 0;
    Window(0, 0, 100, 70);
endif;
View(vh%);
return 1;
end;
```

---

## Key Differences from Other Languages

| Feature | Spike2 Script | Notes |
|---------|---------------|-------|
| Assignment | `:=` | Not `=` |
| Equality test | `=` | Not `==` |
| Comments | `'` | Single quote to end of line |
| String concat | `+` | `"a" + "b"` = `"ab"` |
| Array indexing | `[0]` base | First element is 0 |
| Function call | `FuncName(args)` | Parentheses required |
| No return value | `proc` | Use `func` for return values |
| Pass by reference | `&arg` in declaration | Arrays always by reference |
| Logical true | Non-zero | 1 from comparisons |
| Logical false | Zero | 0 |

---

## Debugging Tips

1. **Set breakpoints**: Click in margin or use `Debug()` command
2. **Inspect variables**: `F7` (locals), `Ctrl+F7` (globals)
3. **Step through**: `Ctrl+F5` (step into), `Shift+F5` (step over), `Alt+F5` (step out)
4. **Enter debug on error**: Preferences → General → "Enter debug on script error"
5. **Print to log**: `PrintLog("Value: %f\n", var)` for tracing
6. **View call stack**: `Ctrl+Shift+F7`

---

## References

- `/Users/alex/Documents/GitHub/Closed_loop_MB/docs/spike2_manual_pdf.md` — Full manual
- `/Users/alex/Documents/GitHub/Closed_loop_MB/scripts/` — Example scripts:
  - `IF_distr01.s2s` — Instantaneous frequency histogram with toolbar UI
  - `bursts/Bursts.s2s` — Burst detection with graphical/dialog parameter selection
  - `surprise/surprise.s2s` — Poisson surprise burst detection
  - `ssmla/autoscore-1.87.s2s` — Sleep scoring with MATLAB integration
  - `ssmla/ug.s2s` — User guide display utility
  - `RatSleepAuto/Rat Sleep Auto.s2s` — Automated rat sleep staging

---

## Quick Reference Card

```spike2
' VARIABLES
var myInt%, myReal, myStr$;
var arr[100], mat[10][20];
var vec[50] := {1,2,3};  ' Initialize (constants only for globals)

' CONTROL FLOW
if condition then ... endif;
if cond then ... else ... endif;
docase case exp1 then ... case exp2 then ... else ... endcase;
repeat ... until condition;
while condition do ... wend;
for i% := 1 to 10 step 2 do ... next;
halt;  ' Exit script

' FUNCTIONS
func Add(a, b) return a + b; end;
proc PrintSum(a, b) PrintLog("%f\n", a+b); return; end;

' ARRAYS
ArrAdd(dest[], src[]); ArrConst(dest[], 0);
ArrDiff(vec[]); ArrSum(vec[], mean, sd);
Len(array[])  ' Length of 1st dimension

' VIEWS
vh% := FileOpen("", 0, 1);  ' Open dialog
View(vh%);                   ' Set current view
FileClose(-1);               ' Close all

' CHANNELS
ChanList(list%[], 2+8+16);   ' Visible event/marker/wavemark
ChanData(chan%, times[], start, end);
Count(chan%, start, end);
MemChan(3);                  ' Memory event channel

' DIALOGS
DlgCreate("Title", x, y);
DlgChan(1, "Prompt", filter);
DlgReal(2, "Prompt", min, max);
DlgShow(var1, var2);  ' Returns 1=OK, 0=Cancel

' TOOLBARS
ToolbarClear();
ToolbarSet(1, "Label", Func%);
Toolbar("Prompt", 511);
ToolbarEnable(1, 0);  ' Disable

' CURSORS
CursorNew(time, 1);
Cursor(1, newTime);
CursorDelete(-1);  ' All

' RESULT VIEWS
rh% := SetINTH(chan%, 100, 0.01, 0);
Process(0, MaxTime(), 0, 1);
View(rh%).[]  ' Access as array
```