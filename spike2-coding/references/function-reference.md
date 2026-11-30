# Spike2 Function Quick Reference

Alphabetical list of commonly used Spike2 script functions with signatures and brief descriptions.

## A
- `Abs(x|x[])` — Absolute value
- `App({type%})` — Get application view handles and info
- `ArrAdd(dest[]{[]...}, source[]{[]...}|value)` — Add array/constant
- `ArrConst(dest[]{[]...}, source[]{[]...}|value)` — Copy array/set constant
- `ArrDiff(dest[])` — Differentiate vector (differences)
- `ArrDiv(dest[], source[]|value)` — Divide array by array/constant
- `ArrDivR(dest[], source[]|value)` — Divide constant/array by array
- `ArrDot(array1[], array2[])` — Dot product
- `ArrFFT(array[], mode%)` — FFT operations
- `ArrFilt(dest[], coeffs[])` — Apply FIR filter
- `ArrIntgl(dest[])` — Integrate (inverse of ArrDiff)
- `ArrMul(dest[], source[]|value)` — Multiply array by array/constant
- `ArrSort(array[], optArray[])` — Sort array
- `ArrSub(dest[], source[]|value)` — Subtract array/constant
- `ArrSubR(dest[], source[]|value)` — Reverse subtract
- `ArrSum(array[], mean, stdev)` — Sum, mean, standard deviation
- `ATan(x)` — Arc tangent
- `Asc(str$)` — ASCII code of first character

## B
- `BinError(chan%, {get|set}, {count|error})` — Bin error/count info
- `Binsize({chan%})` — Bin width of result view
- `BinToX(bin%)` — Convert bin number to x value
- `BRWEndian({mode%})` — Byte order for binary I/O
- `BRead(handle%, var1, var2, ...)` — Binary read
- `BSeek(handle%, pos%)` — Seek in binary file
- `BWrite(handle%, var1, var2, ...)` — Binary write

## C
- `Ceil(x)` — Ceiling (next highest integer)
- `Chan$({chan%})` — Symbolic channel name
- `ChanCalibrate(chan%, {gain}, {offset})` — Calibrate waveform
- `ChanColour(chan%, {item%}, {col%})` — Channel colour override
- `ChanComment$({chan%, new$})` — Get/set channel comment
- `ChanData(chan%, array[], start, end)` — Read event/waveform times
- `ChanDelete(chan%)` — Delete channel
- `ChanDuplicate(chan%, destChan%)` — Duplicate channel
- `ChanHide(chan%)` — Hide channel
- `ChanIndex(chan%)` — Channel index in view
- `ChanKind(chan%)` — Channel type (1-8)
- `ChanList(array%, filter%)` — List channels matching filter
- `ChanMeasure(chan%, type%, start, end)` — Cursor region measurements
- `ChanNew(type%, {port%})` — Create new channel for writing
- `ChanOffset(chan%, {offset})` — Waveform offset
- `ChanOrder(chan%, {order%})` — Channel y-axis order
- `ChanProcessAdd(chan%, cmd%, arg1, arg2)` — Add channel process
- `ChanProcessClear(chan%)` — Clear channel processes
- `ChanProcessCopy(src%, dest%)` — Copy processes
- `ChanProcessInfo(chan%, index%, item%)` — Process info
- `ChanScale(chan%, {scale})` — Waveform scale factor
- `ChanSave(chan%, file$, {flags%})` — Save channel to file
- `ChanSearch(chan%, mode%, start, end, {level}, {width})` — Search for feature
- `ChanSelect(chan%, state%)` — Select/deselect channel
- `ChanShow(chan%)` — Show channel
- `ChanTitle$({chan%, new$})` — Get/set channel title
- `ChanUnits$({chan%, new$})` — Get/set channel units
- `ChanValue(chan%, time, {flags%})` — Get waveform value at time
- `ChanVisible(chan%)` — Visibility state
- `ChanWeight(chan%, {weight})` — Relative vertical space
- `ChanWriteWave(chan%, array[], start, interval)` — Write waveform data
- `Chr$(code%)` — Character from ASCII code
- `Colour(item%, {col%})` — Palette colour
- `Cos(x)` — Cosine
- `Cosh(x)` — Hyperbolic cosine
- `Count(chan%, start, end)` — Count items in time range
- `Cursor({num%, position})` — Get/set cursor position
- `CursorActive(num%, mode%, {param1}, {param2})` — Active cursor mode
- `CursorDelete({num%})` — Delete cursor (-1 = all)
- `CursorExists(num%)` — Test if cursor exists
- `CursorLabel(num%, style%, format$)` — Set cursor label
- `CursorLabelPos(num%, pos%)` — Set cursor label position
- `CursorNew(position, {num%})` — Create new cursor
- `CursorRenumber()` — Renumber cursors by position
- `CursorSearch(num%, searchType%, {param1}, {param2})` — Trigger active search
- `CursorSet(num%, pos1, pos2)` — Set cursor positions
- `CursorValid(num%)` — Active cursor search success
- `CursorVisible(num%, state%)` — Cursor visibility

## D
- `Date$({format%})` — System date as string
- `Debug({enable%})` — Set breakpoint / enable debugging
- `DelStr$(str$, start, len)` — Delete substring
- `DigMark(chan%, code%, time)` — Write digital marker
- `DlgAllow(allow%, idleFunc%, changeFunc%)` — Dialog allowed actions
- `DlgButton(item%, label$, func%, x%, y%)` — Add button to dialog
- `DlgChan(item%, prompt$, filter%, x%, y%)` — Channel selector field
- `DlgCheck(item%, prompt$, x%, y%)` — Checkbox field
- `DlgCreate(title$, x%, y%, wide%)` — Start dialog definition
- `DlgEnable(item%, state%)` — Enable/disable dialog field
- `DlgGetPos(x%, y%, wide%)` — Get dialog position
- `DlgGroup(title$, x%, y%, wide%, high%)` — Group box
- `DlgInteger(item%, prompt$, min, max, x%, y%, wide%)` — Integer field
- `DlgLabel(item$, x%, y%, wide%)` — Static text label
- `DlgList(item%, prompt$, list$[], nItems%, x%, y%, wide%)` — Dropdown list
- `DlgMouse(x%, y%)` — Set mouse position for dialog
- `DlgReal(item%, prompt$, min, max, x%, y%, wide%)` — Real number field
- `DlgShow(var1, var2, ...)` — Show dialog, returns 1=OK, 0=Cancel
- `DlgString(item%, prompt$, maxLen%, x%, y%, wide%)` — String field
- `DlgText(item$, x%, y%, wide%)` — Static text
- `DlgValue(item%)` — Get dialog field value (numeric)
- `DlgValue$(item%)` — Get dialog field value (string)
- `DlgVisible(item%, state%)` — Show/hide dialog field
- `DlgXValue(item%)` — Get x-axis value from dialog
- `Draw({start, end})` — Redraw view
- `DrawAll()` — Redraw all views
- `DrawMode(chan%, mode%, {param})` — Channel display mode

## E
- `EditClear()` — Delete selected text
- `EditCopy()` — Copy to clipboard
- `EditCut()` — Cut to clipboard
- `EditFind(text$, {direction}, {case%})` — Find text
- `EditPaste()` — Paste from clipboard
- `EditReplace(find$, replace$, {flags%})` — Find and replace
- `EditSelectAll()` — Select all text
- `Error$(code%)` — Error message from code
- `EventToWaveform(chan%, destChan%, freq%)` — Convert events to waveform
- `Exp(x)` — Exponential function
- `ExportChanFormat(chan%, format%)` — Set export format
- `ExportChanList(list$)` — Set channels for export

## F
- `FileApplyResource(file$)` — Apply resource file
- `FileClose(handle%, {query%})` — Close file/view
- `FileComment$({new$})` — File comment for time views
- `FileConvert$(src$, {dest$}, {flags%})` — Convert foreign file
- `FileCopy(src$, dest$)` — Copy file
- `FileDate$({handle%})` — File creation date
- `FileDelete(file$)` — Delete file
- `FileGlobalResource({file$})` — Global resource file
- `FileList(path$, array$[], filter$)` — List files/directories
- `FileNew(type%, {flags%})` — New window (1=text, 4=result, 12=XY)
- `FileOpen(name$, mode%, flags%, {prompt$})` — Open file
- `FilePath$({path$})` — Current directory
- `FilePathSet(path$, {create%})` — Set directory
- `FilePrint({start, end, {flags%}})` — Print view
- `FilePrintScreen({title$, {flags%}})` — Print screen
- `FilePrintVisible({flags%})` — Print current view
- `FileQuit()` — Quit application
- `FileSave({handle%})` — Save view
- `FileSaveAs(name$, {flags%}, {format%}, {prompt$})` — Save as
- `FileSaveResource(file$)` — Save resource file
- `FileTime$({handle%})` — File creation time
- `FileTimeDate({handle%, year%, month%, day%, hour%, min%, sec%})` — File date/time
- `FileTimeDateSet(handle%, year%, month%, day%, hour%, min%, sec%)` — Set file date/time
- `FiltApply(chan%, coeffs[]|index%)` — Apply filter to channel
- `FiltAtten(index%, {atten})` — FIR filter attenuation
- `FiltCalc(index%)` — Force FIR coefficient calculation
- `FiltComment$({index%, new$})` — FIR filter comment
- `FiltCreate(type%, freq1, freq2, atten, sampleRate)` — Create FIR filter
- `FiltInfo(index%, item%)` — FIR filter info
- `FiltName$({index%, new$})` — FIR filter name
- `FiltRange(index%)` — Useful sampling rate range
- `FIRMake(coeffs[], type%, freq1, freq2, atten, sampleRate)` — Generate FIR coeffs
- `FIRQuick(coeffs[], type%, freq, atten, sampleRate)` — Quick FIR coeffs
- `FIRResponse(coeffs[], resp[], freq[])` — Frequency response
- `Floor(x)` — Floor (next lowest integer)
- `Frac(x)` — Fractional part
- `FrontView({handle%})` — Get/set front view
- `Func` — Define user function (returns value)

## G
- `GammaP(a, x)` — Incomplete Gamma function
- `GetRate(chan%, start, end)` — User-selected rate

## H
- `HCursor({num%, position})` — Horizontal cursor position
- `HCursorChan(num%)` — Channel for horizontal cursor
- `HCursorDelete({num%})` — Delete horizontal cursor
- `HCursorExists(num%)` — Test horizontal cursor
- `HCursorLabel({num%, style%})` — Horizontal cursor label
- `HCursorLabelPos({num%, pos%})` — Horizontal cursor label position
- `HCursorNew(chan%, position, {num%})` — New horizontal cursor
- `HCursorRenumber()` — Renumber horizontal cursors

## I
- `IIRlp(chan%, freq%, {order%})` — IIR lowpass
- `IIRhp(chan%, freq%, {order%})` — IIR highpass
- `IIRbp(chan%, freq1, freq2, {order%})` — IIR bandpass
- `IIRbs(chan%, freq1, freq2, {order%})` — IIR bandstop
- `IIRnotch(chan%, freq%, {order%})` — IIR notch
- `IIRreson(chan%, freq%, {order%})` — IIR resonator
- `IIRApply(chan%, index%)` — Apply IIR filter bank filter
- `InStr(haystack$, needle$, {start%})` — Find substring
- `Input(prompt$, default, min, max)` — Numeric input dialog
- `Input$(prompt$, default$, maxLen%)` — String input dialog
- `Interact(prompt$, flags%, help%, btn1$, btn2$)` — Toolbar interaction

## L
- `LastTime(chan%, time)` — Previous event time
- `Len(array[]|str$)` — Array length / string length
- `Ln(x)` — Natural logarithm
- `LnGamma(x)` — Log Gamma function
- `Log(x)` — Log base 10
- `LogHandle()` — Log view handle

## M
- `MatDet(mat[][])` — Matrix determinant
- `MatInv(mat[][])` — Matrix inverse
- `MatMul(dest[][], src1[][], src2[][])` — Matrix multiply
- `MatSolve(mat[][], vec[])` — Solve linear equations
- `MatTrans(dest[][], src[][])` — Matrix transpose
- `Max(a, b, ...)` — Maximum value
- `MaxTime()` — Maximum time in view (alias Maxtime)
- `Maxtime()` — Maximum time in view
- `MemChan(type%, {flags%})` — Create memory channel
- `MemDeleteItem(chan%, index%)` — Delete memory channel item
- `MemDeleteTime(chan%, type%, start, end)` — Delete by time range
- `MemGetItem(chan%, index%, code%[], real[])` — Get memory channel item
- `MemImport(dest%, src%, start, end)` — Import to memory channel
- `MemSave(memChan%, diskChan%, type%)` — Save memory to disk
- `MemSetItem(chan%, index%, time, code%[], real[])` — Set memory channel item
- `Message(text$)` — Message box with OK
- `Mid$(str$, start, len)` — Substring
- `Min(a, b, ...)` — Minimum value
- `MoveBy(lines%, {chars%})` — Move relative in text view
- `MoveTo(line%, {char%}, {extend%})` — Move to position in text view

## N
- `NextTime(chan%, time)` — Next event time

## O
- `Optimise({chan%, start, end})` — Optimise y-range

## P
- `PCA(data[][], coeffs[][], scores[][])` — Principal component analysis
- `PaletteGet(entry%)` — Get palette RGB
- `PaletteSet(entry%, r%, g%, b%)` — Set palette RGB
- `PlayOffline(key$, {flags%})` — Play waveform offline
- `PlayWaveAdd(key$, file$, {repeats%})` — Add to play wave list
- `PlayWaveChans(key$, {mask%})` — Set DAC channels for wave
- `PlayWaveCopy(key$, srcKey$)` — Copy waveform
- `PlayWaveCycles(key$, {cycles%})` — Set repeats
- `PlayWaveDelete({key$})` — Delete from play wave list
- `PlayWaveEnable(key$, state%)` — Enable/disable waveform
- `PlayWaveInfo$({key$})` — Waveform info
- `PlayWaveLabel$({key$, new$})` — Waveform label
- `PlayWaveLink$({key$, new$})` — Waveform link
- `PlayWaveRate({rate})` — Base replay rate
- `PlayWaveSpeed({factor})` — Speed factor
- `PlayWaveStatus$({key$})` — Waveform status
- `PlayWaveStop()` — Stop playback
- `PlayWaveTrigger(key$, state%)` — Trigger state
- `Pow(x, y)` — x to power y
- `Print(format$, ...)` — Formatted output to file
- `PrintLog(format$, ...)` — Formatted output to log
- `Print$(format$, ...)` — Formatted string
- `Proc` — Define user procedure (no return)
- `Profile(key$, item$, default$, result$)` — Registry/preferences
- `ProgKill(handle%)` — Kill process
- `ProgRun(cmd$, {flags%}, {x%}, {y%}, {w%}, {h%})` — Run program
- `ProgStatus(handle%)` — Process status

## Q
- `Query(text$, btn1$, btn2$)` — Yes/No dialog

## R
- `Rand()` — Uniform random 0-1
- `RandExp(mean)` — Exponential random
- `RandNorm(mean, sd)` — Normal random
- `RateBetween(chan%, start, end)` — Event rate in range
- `Read(var1, var2, ...)` — Read from text file
- `ReadSetup(sep$, term$, {flags%})` — Read/ReadStr separators
- `ReadStr(str$, var1, var2, ...)` — Parse string
- `Right$(str$, len)` — Rightmost characters
- `Round(x)` — Round to nearest integer

## S
- `SampleAbort()` — Abort sampling
- `SampleAutoCommit({state%})` — Auto-commit on stop
- `SampleAutoFile({state%})` — Auto-file naming
- `SampleAutoName$({template$})` — Auto-file template
- `SampleCalibrate(chan%, gain, offset)` — Sampling calibration
- `SampleChanInfo(chan%, item%)` — Sampling channel info
- `SampleClear()` — Clear sampling config
- `SampleEvent(chan%, port%, {flags%})` — Add event channel
- `SampleDigMark(chan%, port%, {flags%})` — Add digital marker
- `SampleKeyMark(chan%)` — Add keyboard marker
- `SampleLimitSize(size%)` — File size limit
- `SampleLimitTime(time%)` — Time limit
- `SampleMode(mode%)` — Sampling mode
- `SampleOptimise({chan%})` — Optimise rates
- `SampleRepeats(n%)` — Sequence repeats
- `SampleSeqClock({rate})` — Sequencer clock
- `SampleSeqCtrl(method%, {arg1}, {arg2})` — Sequencer jump control
- `SampleSequencer(file$)` — Set sequencer file
- `SampleSequencer$()` — Get sequencer file
- `SampleStart()` — Start sampling
- `SampleStatus()` — Sampling state
- `SampleStop()` — Stop sampling
- `SampleText(chan%)` — Add text marker channel
- `SampleTimePerAdc({interval})` — ADC conversion interval
- `SampleTitle$({title$})` — Sampling title
- `SampleTrigger({state%})` — Triggered sampling
- `SampleUsPerTime({us})` — Microseconds per time unit
- `SampleWaveform(chan%, port%, freq%, {flags%})` — Add waveform channel
- `SampleWaveMark(chan%, port%, freq%, {flags%})` — Add WaveMark channel
- `ScriptRun(file$, {flags%})` — Run script on exit
- `Seconds()` — Relative time in seconds
- `Selection$()` — Selected text
- `SerialOpen(port%, baud%, {parity%}, {data%}, {stop%}, {handshake%})` — Open serial port
- `SerialRead({max%})` — Read from serial
- `SerialWrite(text$)` — Write to serial
- `SerialClose()` — Close serial port
- `SerialCount()` — Bytes available
- `SetAverage(chan%, points%, {flags%})` — Create average result view
- `SetEvtCrl(chan%, bins%, binSize, preTrig, trigChan%)` — Event correlation
- `SetINTH(chan%, bins%, binSize, offset)` — Interval histogram
- `SetPhase(chan%, bins%, binSize, preTrig, trigChan%, cycleChan%)` — Phase histogram
- `SetPower(chan%, fftSize%, window%, {flags%})` — Power spectrum
- `SetPSTH(chan%, bins%, binSize, preTrig, trigChan%)` — PSTH
- `SetResult(bins%, binSize, offset, title$, xUnits$, yUnits$, chTitle$)` — Custom result view
- `SetWaveCrl(chan%, bins%, binSize, preTrig, trigChan%)` — Waveform correlation
- `SetWaveCrlDC({state%})` — DC handling for waveform correlation
- `Sin(x)` — Sine
- `Sinh(x)` — Hyperbolic sine
- `Sound(freq%, {dur%})` — Play tone
- `Sqrt(x)` — Square root
- `Str$(number)` — Number to string
- `System()` — System revision number
- `System$({item%})` — System name / environment variable

## T
- `Tan(x)` — Tangent
- `Tanh(x)` — Hyperbolic tangent
- `Time$({format%})` — System time as string
- `TimeDate(year%, month%, day%, hour%, min%, sec%)` — System date/time
- `ToolbarClear()` — Clear all toolbar buttons
- `ToolbarEnable(btn%, state%)` — Enable/disable button
- `ToolbarSet(index%, label$, func%)` — Add button with callback
- `ToolbarText(text$)` — Set toolbar message
- `Toolbar(prompt$, flags%)` — Show toolbar
- `ToolbarVisible({state%})` — Toolbar visibility
- `Trunc(x)` — Truncate to integer
- `Toolbar()` — Display toolbar

## U
- `U1401Close()` — Release 1401
- `U1401Ld(file$)` — Load 1401 commands
- `U1401Open()` — Open 1401
- `U1401Read(var1, var2, ...)` — Read from 1401
- `U1401To1401(array%)` — Transfer array to 1401
- `U1401ToHost(array%)` — Transfer array from 1401
- `U1401Write(text$)` — Write to 1401
- `UCase$(str$)` — Uppercase string

## V
- `Val(str$)` — String to number
- `View({handle%})` — Get/set current view
- `ViewColour(item%, {col%})` — View colour override
- `ViewFind(title$)` — Find view by title
- `ViewKind({handle%})` — View type (0=time, 1=text, 4=result, 12=XY)
- `ViewLink(handle%)` — Linked time view handle
- `ViewList(array%, type%)` — List view handles
- `ViewStandard({handle%})` — Reset to standard state
- `ViewUseColour({state%})` — Monochrome/colour

## W
- `Window(x%, y%, w%, h%)` — Window position/size
- `WindowDuplicate({handle%})` — Duplicate time view
- `WindowGetPos(x%, y%, w%, h%)` — Get window position
- `WindowSize(w%, h%)` — Window size
- `WindowTitle$({title$})` — Window title
- `WindowVisible({state%})` — Window visibility (0=hide, 1=show, 2=iconise, 3=maximise)

## X
- `XAxis({state%})` — X axis visibility
- `XAxisMode({mode%})` — X axis drawing mode
- `XAxisStyle({style%}, {n%})` — X axis tick style
- `XHigh()` — Displayed x-axis end
- `XLow()` — Displayed x-axis start
- `XRange(start, end)` — Set x-axis range for next draw
- `XScroller({state%})` — X scroller visibility
- `XTitle$({title$})` — X axis title
- `XToBin(x)` — Convert x value to bin number
- `XYAddData(chan%, x[], y[])` — Add data to XY channel
- `XYColour(chan%, {col%})` — XY channel colour
- `XYCount(chan%)` — Number of XY points
- `XYDelete(chan%, start, count)` — Delete XY points
- `XYDrawMode(chan%, mode%, {size%})` — XY draw mode
- `XYGetData(chan%, x[], y[])` — Get XY data
- `XYInCircle(chan%, x, y, r)` — Count points in circle
- `XYInRect(chan%, xl, yl, xh, yh)` — Count points in rectangle
- `XYJoin(chan%, {join%})` — Point joining method
- `XYKey({show%}, {trans%})` — Key visibility
- `XYRange(chan%, xl, yl, xh, yh)` — Bounding rectangle
- `XYSetChan(chan%, maxPoints%, {join%}, {sort%})` — Create/modify XY channel
- `XYSize(chan%, {maxPoints%})` — Max points in channel
- `XYSort(chan%, {sort%})` — Sort order

## Y
- `YAxis({state%})` — Y axis visibility
- `YAxisLock({state%})` — Y axis locking for grouped channels
- `YAxisMode({mode%})` — Y axis drawing mode
- `YAxisStyle({style%}, {n%})` — Y axis tick style
- `YHigh({chan%})` — Y axis upper limit
- `YLow({chan%})` — Y axis lower limit
- `YRange(chan%, low, high)` — Set y-axis range
- `Yield({time%})` — Yield CPU time slice