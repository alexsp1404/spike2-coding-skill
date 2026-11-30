# Spike2 Quick Reference Card

## Syntax Basics

```spike2
' Comment
var x, y%, z$;           ' Declare (real, int, string)
x := 1.5; y% := 2; z$ := "hello";
x += 1;                  ' Add assignment
const PI := 4*ATan(1);   ' Constant
```

## Control Flow

```spike2
if cond then ... endif;
if cond then ... else ... endif;
docase case c1 then ... case c2 then ... else ... endcase;
repeat ... until cond;
while cond do ... wend;
for i% := 1 to 10 step 2 do ... next;
halt;                    ' Exit script
return value;            ' In func
return;                  ' In proc
```

## Functions

```spike2
func Name(arg1, &arg2Ref)  ' & = by reference
    var local;
    return result;
end;

proc Name(arg1, arg2[])
    var local;
    return;
end;
```

## Arrays

```spike2
var v[100], m[10][20], s$[5];
v[0] := 1; m[5][3] := 2.5;
v[3:5] := {1,2,3};       ' Subset (start:size)
func F(arr[]) ...        ' Vector param
func F(mat[][]) ...      ' Matrix param
trans(v) or v`           ' Transpose
diag(m)                  ' Diagonal vector
```

## View Handles

```spike2
vh% := FileOpen("", 0, 1);  ' Open dialog, returns handle
View(vh%);                   ' Set current view
ViewKind(vh%);               ' 0=time, 1=text, 4=result, 12=XY
FileClose(-1);               ' Close all views
FrontView(vh%);              ' Bring to front
LogHandle()                  ' Log view handle
App(3)                       ' This script's view
```

## Channel Operations

```spike2
ChanKind(chan%)              ' 1=wave, 2=event, 3=level, 4=marker, 5=wavemark, 6=realmark, 7=realwave, 8=textmark
ChanList(list%[], filter)    ' List channels
ChanData(chan%, arr[], t1, t2)  ' Read times/values
Count(chan%, t1, t2)         ' Count items
NextTime(chan%, t)           ' Next event after t
LastTime(chan%, t)           ' Last event before t
MemChan(type)                ' 3=event, 4=level, 7=realmark
MemImport(dest, src, t1, t2) ' Copy to memory
MemSave(mem, disk, type)     ' Save to disk
ChanDelete(chan%)            ' Delete channel
ChanShow/Hide/Select         ' Visibility
ChanTitle$/Comment$/Units$   ' Get/set metadata
```

## Dialogs

```spike2
DlgCreate("Title", x, y, w);
DlgChan(1, "Prompt", filter);        ' Channel selector
DlgReal(2, "Prompt", min, max);      ' Real input
DlgInteger(3, "Prompt", min, max);   ' Int input
DlgList(4, "Prompt", list$[], n);    ' Dropdown
DlgCheck(5, "Prompt");               ' Checkbox
DlgButton(1, "OK", Func%);           ' Button with callback
DlgText("Static text", x, y, w);     ' Label
DlgGroup("Group", x, y, w, h);       ' Group box
ok% := DlgShow(var1, var2, ...);     ' Returns 1=OK, 0=Cancel
DlgValue(n), DlgValue$(n)            ' Get field value
DlgEnable(n, state)                  ' Enable/disable
```

## Toolbars

```spike2
ToolbarClear();
ToolbarSet(idx, "Label", Func%);
ToolbarEnable(btn, onOff);
ToolbarText("Message");
Toolbar("Prompt", flags);  ' flags: 1=ok, 2=cancel, 4=help, 8=close, 16=text, 32=buttons, 64=idle, 128=prompt, 256=toolbar
' Common: 511 = all features
```

## Cursors

```spike2
CursorNew(pos, num)          ' Create cursor
Cursor(num, pos)             ' Get/set position
CursorDelete(num)            ' Delete (num=-1: all)
CursorExists(num)            ' Test exists
CursorActive(num, mode)      ' Active cursor mode
CursorLabel(num, style, fmt) ' Label format
CursorLabelPos(num, pos)     ' Label position
CursorRenumber()             ' Renumber by position
XLow(), XHigh()              ' Display range
```

## Result Views

```spike2
SetINTH(chan, bins, binSize, offset)  ' Interval histogram
SetPSTH(chan, bins, binSize, pre, trig) ' Peri-stimulus
SetPower(chan, fftSize, window, flags)  ' Power spectrum
SetResult(bins, binSize, off, title, xU, yU, chT) ' Custom
Process(t1, t2, clear, optimise)    ' Fill result view
Binsize()                          ' Bin width
BinToX(bin), XToBin(x)             ' Bin <-> X conversion
View(vh%, ch%).[]                  ' Access as array
View(vh%, ch%).[start:size]        ' Array subset
```

## Array Arithmetic

```spike2
ArrAdd(dest, src|val)      ' dest += src
ArrConst(dest, src|val)    ' dest = src
ArrDiff(dest)              ' Differences
ArrIntgl(dest)             ' Integrate (inverse)
ArrMul(dest, src|val)      ' dest *= src
ArrDiv(dest, src|val)      ' dest /= src
ArrDivR(dest, src|val)     ' dest = src/dest
ArrSub(dest, src|val)      ' dest -= src
ArrSubR(dest, src|val)     ' dest = src-dest
ArrSum(arr, mean, sd)      ' Sum, mean, SD
ArrDot(a, b)               ' Dot product
ArrSort(arr, optArr)       ' Sort
ArrFFT(arr, mode)          ' FFT
ArrFilt(dest, coeffs)      ' FIR filter
Len(arr)                   ' Length (1st dim)
```

## Math (also work on arrays)

```spike2
Abs, Sqrt, Exp, Ln, Log
Sin, Cos, Tan, ATan
Sinh, Cosh, Tanh
Max, Min
Round, Floor, Ceil, Trunc, Frac
Pow(x, y)
Rand, RandNorm, RandExp
GammaP, LnGamma
```

## Strings

```spike2
Len(s$), Len(arr)
Left$(s$, n), Right$(s$, n), Mid$(s$, start, len)
UCase$(s$), LCase$(s$)
Str$(num), Val(s$)
Print$(fmt, ...)           ' sprintf-style
ReadStr(s$, v1, v2)        ' Parse
InStr(haystack, needle, start)
Chr$(code), Asc(s$)
DelStr$(s$, start, len)
```

## File I/O

```spike2
' Text
fh% := FileOpen("file.txt", 8, 0)  ' 8=write, 9=read, 10=append
Print(fmt, ...)       ' Write
Read(v1, v2)          ' Read
FileClose(fh%)

' Binary
fh% := FileOpen("file.dat", 10, 0)  ' 10=write, 11=read
BWrite(fh%, arr)      ' Write array
BRead(fh%, arr)       ' Read array
BSeek(fh%, pos)
FileClose(fh%)
```

## Digital Filtering

```spike2
FIRMake(coeffs[], type, f1, f2, atten, sr)  ' Generate FIR
' type: 1=low, 2=high, 3=band, 4=stop
FiltApply(chan, coeffs[]|index)  ' Apply to channel
ArrFilt(dest, coeffs)            ' Apply to array
IIRlp/hp/bp/bs/notch(chan, f, order)  ' IIR filters
```

## Key Constants

```spike2
' Channel filters
1  Waveform     2  Event       4  Level       8  Marker
16 WaveMark     32 RealMark    64 RealWave    128 TextMark
65536 Visible   131072 Selected 4096 Memory   8192 Disk
16384 NoDup     262144 NoneOK

' WindowVisible states
0 Hide   1 Show   2 Iconise   3 Maximise

' Toolbar flags (sum for combination)
1 OK   2 Cancel   4 Help   8 Close   16 Text   32 Buttons   64 Idle   128 Prompt   256 Toolbar
511 = All features
```

## Common Shortcuts

| Key | Action |
|-----|--------|
| F1 | Help on keyword |
| F7 | Locals window |
| Ctrl+F7 | Globals window |
| Ctrl+Shift+F7 | Call stack |
| Ctrl+F5 | Step into |
| Shift+F5 | Step over |
| Alt+F5 | Step out |
| Ctrl+Alt+F2 | Run to cursor |
| Ctrl+Shift+F5 | Run |
| Ctrl+Alt+Shift+F5 | Stop |

## Channel Types (ChanKind)

| Value | Type |
|-------|------|
| 1 | Waveform |
| 2 | Event |
| 3 | Level |
| 4 | Marker |
| 5 | WaveMark |
| 6 | RealMark |
| 7 | RealWave |
| 8 | TextMark |

## View Types (ViewKind)

| Value | Type |
|-------|------|
| 0 | Time |
| 1 | Text |
| 4 | Result |
| 12 | XY |
| 13 | Spike shape |
| 14 | Spike monitor |
| 15 | Multimedia |

## Operators Precedence (high to low)

```
`, [] ()    Transpose, subscript, brackets
- not       Unary minus, logical not
* / mod     Multiply, divide, modulus
+ -         Add, subtract
< <= > >=   Comparisons
= <>        Equality
and band    Logical and, bitwise and
or xor bor bxor  Logical or, xor, bitwise
?:          Ternary
```

## Assignment vs Comparison

```spike2
x := 1      ' Assignment (no return value)
x = 1       ' Comparison (returns 1 or 0)
' Cannot chain: a:=b:=c  (ILLEGAL)
```

## Boolean Logic

```spike2
0 = false, non-zero = true
Comparisons return 1 (true) or 0 (false)
not 0 = 1, not (non-zero) = 0
and, or, xor = logical (return 0/1)
band, bor, bxor = bitwise (integers only)
```

---

## Minimal Working Script

```spike2
'$Minimal|Minimal Spike2 script
var vh%;
vh% := FileOpen("", 0, 1);  ' Open file dialog
if vh% > 0 then
    Message("Opened: " + FileName$());
    FileClose(0, -1);
endif;
halt;
```

---

## Pro Tips

1. **Always declare variables** with `var` before use
2. **Use `:=` for assignment**, `=` for comparison
3. **Arrays are 0-indexed**, size N = indices 0 to N-1
4. **Pass arrays by reference** automatically (use `[]` in func declaration)
5. **View handles are integers** - store in `%` variables
6. **Use `Profile()`** to persist settings between runs
7. **`PrintLog()`** for debug output to Log window
8. **`Yield(10)`** in long loops to keep UI responsive
9. **Check `ViewKind()`** before operating on views
10. **Close memory channels** with `ChanDelete()` to avoid leaks