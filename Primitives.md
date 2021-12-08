GP has many primitives included in the binary itself, 245 to be exact. This page is just a small directory for all of them. 
The primitives are listed here the same way they are when using the `(help)` command.
Some, or most , of the functions listed here might never be seen by you. But it is important to now that they exist because all of GP is based on the use of primitives.


\
\
**-- Basics --**
| Primitive name | Quick reference  |
| --- | ---  |
| help | Get list of commands or help on a particular command. Ex. help newArray |
| log | Print to the console operation for low-level debugging. Print all arguments. Ex. log 'hello!' 1 true |
| exit | Quit from GP. |

\
\
**-- Control Structures --**
| Primitive name | Quick reference  |
| --- | ---  |
| if | Do statements if first argument is true. Ex. if true { print 'yes!' } |
| repeat | Repeat some statements the given number of times. Ex. repeat 10 { print 'hello' } |
| while | Repeat some statements as long the condition is is true. Ex. { x = 1; while (x <= 10) { print x; x += 1 }} |
| for | Repeat some statements with the given variable having a range of values. Ex. for x 10 { print x } |
| animate | Repeat some statements indefinitely. When running in a task, wait at the end of the loop for the next display cycle. |
| waitUntil | Wait for a condition to become true. When running in a task, wait for the next display cycle. |

\
\
**-- Variables --**
| Primitive name | Quick reference  |
| --- | ---  |
| = | Set the value of a variable. Ex. score = 0 |
| += | Change the value of a variable. Ex. score += 100 |
| my | Return the value of an instance variable. |
| setMy | Set the value of an instance variable. |
| increaseMy | Change the value of an instance variable. |
| local | Used to declare and initialize a local variable. |
| global | Return the value of the given global variable. Ex. (global 'scale') |
| setGlobal | Set the value of the given global variable. Ex. setGlobal 'scale' 2 |
| shared | Return the value of the given shared (module) variable. Ex. (shared 'scale') |
| setShared | Set the value of the given shared (module) variable. Ex. setShared 'scale' 2 |
| increaseShared | Increase the value of the given shared (module) variable by the given amount. |

\
\
**-- Math --**
| Primitive name | Quick reference  |
| --- | ---  |
| + | Ex. (3 + 4) -> 7 |
| - | Ex. (3 - 4) -> -1 |
| * | Ex. (3 * 4) -> 12 |
| / | Ex. (12 / 4) -> 3 |
| % | Ex. (11 % 4) -> 3 |
| abs | Return the absolute value of an integer. Ex. (abs -7) -> 7 |
| rand | Return a random integer. Optionally takes two arguments to specify range. Ex. (rand 0 1) |
| toFloat | Convert an integer value to a Float. Ex. (toFloat 2) |
| truncate | Truncate a float value to an integr. Ex. (truncate 2.9) -> 2 |
| sqrt | The square root of a number. Ex. (sqrt 2) |
| sin | The sine of a number. Ex. (sin 0) |
| cos | The cosine of a number. Ex. (cos 0) |
| tan | The tangent of a number. Ex. (tan 1) |
| atan | The the angle made by a right triangle with the given opposite and adjacent side lengths. Ex. (atan 1 1) |
| exp | Return e raised to the given power. Ex. (exp 1) |
| ln | Return the natural logarithm (base e) of a number. Ex. (log 10) |

\
\
**-- Comparisons --**
| Primitive name | Quick reference  |
| --- | ---  |
| < | Ex. (3 < 4) -> true |
| <= | Ex. (3 <= 3) -> true |
| == | Ex. (3 == 4) -> false |
| != | Ex. (3 != 4) -> true |
| >= | Ex. (3 >= 4) -> false |
| > | Ex. (3 > 3) -> false |
| === | Identity test. Return true if the two arguments are the exact same object. Ex. ((array) === (array)) -> false |
| compareFloats | Compare two numbers, a and b, as floats using all bits of the mantissa (normal comparisons ignore some of the least significant bits). Return -1 if a < b, 0 if a == b, and 1 if a > b. Eg. (compareFloats  (13 * (1 / 1000)) (13 / 1000)) |
| isNil | Return true if the argument is nil. Ex. (isNil nil) |
| notNil | Return true if the argument is not nil. Ex. (notNil nil) |

\
\
**-- Logical Operations --**
| Primitive name | Quick reference  |
| --- | ---  |
| and | Logical AND. Return true only if both arguments are true. Ex. (and true false) -> false |
| or | Logical OR. Return true if either argument is true. Ex. (or true false) -> true |
| not | Logical NOT. Return true if argument is false and return false if argument is true. Ex. (not true) -> false |

\
\
**-- Bitwise Operations --**
| Primitive name | Quick reference  |
| --- | ---  |
| & | Bitwise AND of two integers. Ex. (2 & 3) -> 2 |
| | | Bitwise OR of two integers. Ex. (3 | 4) -> 7 |
| ^ | Bitwise XOR of two integers. Ex. (2 ^ 3) -> 1 |
| << | Left shift. Ex. (1 << 3) -> 8 |
| >> | Arithmetic (signed) right shift. Ex. (-100 >> 2) -> -25 |
| >>> | Logical (unsigned) right shift. Ex. (-100 >>> 2) -> 1073741799 |

\
\
**-- Arrays --**
| Primitive name | Quick reference  |
| --- | ---  |
| newArray | Return a new array of a given size. Arguments: size [fillValue] Ex. myArray = (newArray 10) |
| array | Return a new array containing the arguments. Ex. print (array 1 2 3 'go') |
| count | Return the number of elements in an array or string. Ex. (count (array 'apple' 'orange' 'grapefruit')) |
| at | Return the Nth element of an array (the first index is 1). Ex. (at myArray 1) |
| atPut | Set the Nth element of an array (the first index is 1). Ex. atPut myArray 1 'First element' |
| copyArray | Copy all or part of the given array into a new array. Arguments: array newSize startIndex Ex. copyArray myArray 2 1 |
| fillArray | Fill the array (or part of it) with the given value. Arguments: array fillValue [startIndex endIndex]. Ex. fillArray myArray 0 |
| replaceArrayRange | Replace a subrange of an array with data from another (or the same) array. Arguments: array startIndex endIndex sourceArray [sourceStartIndex]. Ex. replaceArrayRange myArray 1 2 (array 3 4) |

\
\
**-- Strings --**
| Primitive name | Quick reference  |
| --- | ---  |
| substring | Return a string containing the letters from start through end of the given string. If end is omitted, copy from start through the end of the string. Arguments: string start [end] Ex. substring 'smiles' 2 5 |
| joinStringArray | Return a new string that joins (concatenates) the strings in an array. Arguments: array [firstStringIndex lastStringIndex] |
| lines | Split a string into an array of lines. |
| words | Split a string into an array of words. Ex. words 'The owl and the pussycat went to sea' |
| letters | Split a string into an array of letters. A letter is a string containing the base letter plus zero or more modifiers (e.g. accent marks). |
| string | Return a new string containing the arguments as raw bytes. Ex. myString = (string 71 80 32 105 115 32 70 117 110 33) |
| nextMatchIn | Return the index of the next match of the first argument string in second argument string or nil if not found. Arguments: soughtString stringToSearch [startIndex] Ex. (nextMatchIn 'mile' 'smile') |

\
\
**-- Files --**
| Primitive name | Quick reference  |
| --- | ---  |
| readFile | Return a String or BinaryData with the contents of a file. Return nil if the file does not exist. Arguments: fileName [binaryFlag] |
| writeFile | Write a String or BinaryData to a file, overwriting any previous contents. Arguments: fileName stringOrBinaryData |
| deleteFile | Delete a file or an empty directory. Arguments: fileOrDirectoryName |
| renameFile | Rename a file or directory. Arguments: oldName newName |
| setFileMode | Set the file mode (i.e. permission bits). Arguments: filename mode |
| listFiles | List the files in the given directory. Arguments: [directoryName] |
| listDirectories | List the subdirectories in the given directory. Arguments: [directoryName] |
| makeDirectory | Create a directory with the given path. Arguments: directoryPath |
| absolutePath | Return the absolute path for the given relative path. Ex. (absolutePath '.') |
| appPath | Return the absolute path for application. Ex. (appPath) |
| userHomePath | Return the path to the user's home folder. |
| listEmbeddedFiles | Return an array of names for embedded files. |
| readEmbeddedFile | Return a String or BinaryData with the contents of the given embedded file. Return nil if the file does not exist. Arguments: fileName [binaryFlag] |

\
\
**-- File Streams --**
| Primitive name | Quick reference  |
| --- | ---  |
| openFilestream | Open a new filestream. Arguments: fileName |
| filestreamReadByte | Get the next byte from the given filestream. Arguments: aFileStream |
| filestreamReadLine | Get the next line from the given filestream, assumed to be a UTF-8 encoded text file. If no line break is found within 1000 bytes, return that 1000 bytes. Arguments: aFileStream |
| closeFilestream | Close a filestream. Arguments: aFileStream |

\
\
**-- Functions --**
| Primitive name | Quick reference  |
| --- | ---  |
| to | Define a function for all objects. Ex. to sayHello name { print 'Hello,' name } |
| method | Define a method on objects of a certain class. Arguments: method name, class name, arg names, body. |
| return | Exit from a function, optionally returning a value. Ex. to lifeTheUnivereAndEverything { return 42 } |
| argCount | Return the number of arguments to a function. Ex. to countArgs { print (argCount) } |
| arg | Return the Nth argument of a function. Ex. to say { print (arg 1) } |
| lastReceiver | Return the receiver of the most recent method call or nil if there were no method calls. |
| call | Call a function. The first argument is either the function name or a function object. Ex. (call '+' 1 2) |
| callWith | Call a function with an array of arguments. Ex. (call '+' (array 1 2)) |
| function | Return a new function object. Arguments: arg names, body. Ex. function arg1 { print 'Hello,' arg1 } |
| parse | Parse a string as GP code. Ex. parse 'print 42' |
| primitives | Return a list of primitives built into the virtual machine. |
| comment | Does nothing. Used to add comments to functions/methods. The argument is a string containing the comment. |
| globalFuncs | Return the dictionary of global functions (functions defined with 'to'). Ex. (globalFuncs) |

\
\
**-- Objects --**
| Primitive name | Quick reference  |
| --- | ---  |
| new | Return a new instance of a class. First arg is class name, remaining (optional) args are initial field values. Ex. inspect (new 'Class') |
| newIndexable | Return a new instance of a class with indexable fields. First arg is class name, second is indexable field count. Optional additional args are initial field values. Ex. inspect (newIndexable 'Array' 3) |
| clone | Return a shallow copy of the given object. |
| getField | Return the value an object field, by name or index. Ex. (getField p 'x') |
| setField | Set the value an object field, by name or index. Ex. setField p 'x' 42 |
| toString | Return a string representing the object. Ex. (17 toString) -> '17' |
| isClass | Return true if the first parameter is of the given class. The second argument may be either a class name or a class object. Ex. (isClass 123 'Integer') |
| classOf | Return the class of an object. Ex. inspect (classOf 'hello') |
| hash | Return a non-negative, immutable hash value for this object. Ex. hash 'hello' |

\
\
**-- Binary Data --**
| Primitive name | Quick reference  |
| --- | ---  |
| newBinaryData | Return a new BinaryData with the given number of bytes. Arguments: [byteCount] |
| byteCount | Return the number of bytes in a BinaryData or string. For a string, this is the number bytes in its UTF-8 representation, not the number of letters. Ex. byteCount 'ö' |
| byteAt | Return the byte at the given byte index in a BinaryData or string. Arguments: string byteIndex |
| byteAtPut | Set the byte value (0-255) at the given byte index in a BinaryData. Arguments: binaryData byteIndex byteValue |
| replaceByteRange | Replace a subrange of a BinaryData with data from another (or the same) BinaryData or a String. Arguments: binaryData startIndex endIndex sourceBinaryData [sourceStartIndex]. |
| stringFromByteRange | Return a string containing the given byte range of a BinaryData. Arguments: binaryData startIndex endIndex |
| intAt | Return the integer value at the given byte index in a BinaryData. Arguments: binaryData index [bigEndianFlag] |
| intAtPut | Set the integer value at the given byte index in a BinaryData. Arguments: binaryData index int [bigEndianFlag] |
| uint32At | Return the 32-bit unsigned integer value at the given byte index in a BinaryData. Arguments: binaryData index [bigEndianFlag] |
| uint32AtPut | Set the 32-bit unsigned integer value at the given byte index in a BinaryData. Arguments: binaryData index largeInteger [bigEndianFlag] |
| float32At | Return the float value at the given byte index in a BinaryData. Arguments: binaryData index [bigEndianFlag] |
| float32AtPut | Set the float value at the given byte index in a BinaryData. Arguments: binaryData index float [bigEndianFlag] |
| deflate | Compress a String or BinaryData using the Deflate algorithm and return the result. Arguments: data |
| inflate | Decompress data using the Inflate algorithm and return the result. If stringFlag is true, return the result as a String. Arguments: compressedData [stringFlag] |
| crc | Return the CRC-32 (or Adler-32, if adlerFlag is true) checksum for the given String or BinaryData. lastCRC can be provided to combine CRCs. Arguments: data [adlerFlag lastCRC] |
| sha256 | Return the digest of the SHA 256 hash value for the given String or BinaryData. Arguments: data |
| sha1 | Return the 20-byte SHA-1 hash for the given String or BinaryData. Arguments: data |

\
\
**-- Graphics: Pixel Manipulation --**
| Primitive name | Quick reference  |
| --- | ---  |
| getPixelAlpha | Return the alpha value of a pixel. Arguments: pixelData offset. |
| getPixelRGB | Return the RGB value of a pixel (a 24 bit integer). Arguments: pixelData offset. |
| setPixelRGBA | Set the color of a pixel. Arguments: pixelData offset [red green blue alpha]. |
| fillPixelsRGBA | Fill a bitmap with a color. Arguments: pixelData [red green blue alpha]. |

\
\
**-- Graphics: Utilities --**
| Primitive name | Quick reference  |
| --- | ---  |
| applyMask | Erase (i.e. make transparent) portions of a bitmap using a mask bitmap. If the optional reverse flag is true, the mask is used to cut a hole. Otherwise, it is used as a stencil. Arguments: dstBitmap maskBitmap [reverseFlag]. |
| floodFill | Change the color of the solid-colored portion of a bitmap containing the seed point to a new color. The optional threshold argument is an integer from 0 to 7 (0 if omitted) that controls how precisely pixels must match the color at the seed point to be included in the region. 0 means 'exact match' and 7 is the most forgiving. Arguments: dstBitmap seedX seedY color [threshold] |
| quadaticBezier | Compute a point on the quadratic Bezier curve from p0 to p1 with control point c. Arguments: x0 y0 x1 y1 cx cy step totalSteps |
| unmultiplyAlpha | Unmultiply pre-multiplied alpha in the given bitmap. Arguments: bitmap |
| interpolatedPixel | Return the interpolated color at the given location. x and y are 1-based. Store the result in the given color object, if provided. Arguments: bitmap x y [color] |
| bitmapsTouch | Return true if any corresponding pixels in the two bitmaps are not transparent (alpha < alphaThreshold). Arguments: bitmap1 bitmap2 [alphaThreshold] |
| rectanglesTouch | Return true if two Rectangles overlap. |

\
\
**-- Classes --**
| Primitive name | Quick reference  |
| --- | ---  |
| defineClass | Define or update a class. First arg is class name, remaining args are field names. Ex. defineClass Point x y |
| classComment | Add a comment to a class. A class can have multiple comments. First arg is class name, second is the comment string. |
| classes | Return an array of all defined classes. |
| class | Return the class with the given name or index. |
| addClass | Low-level. Add a class object to the class table. |

\
\
**-- System --**
| Primitive name | Quick reference  |
| --- | ---  |
| version | Return the GP version string. |
| msecsSinceStart | Return the number of millseconds since GP started. This wraps around roughly every 12 days. |
| time | Return an array containing the GMT seconds and microseconds since midnight, January 1, 2000, the local time offset from GMT (seconds west), and the daylight savings flag. |
| sleep | Sleep (i.e. pause) for the given number of milliseconds. Ex. sleep 1000 |
| commandLine | Return an array containing the command and arguments used to launch GP. |
| platform | Return a string describing the platform (e.g. 'iOS'). |
| [exec](https://github.com/0gp/GP-CommunityEdition/wiki/Exec)| Ask the OS to execute a command (a string) with zero or more argument strings. Return the pid of the exec-ed process |
| [execStatus](https://github.com/0gp/GP-CommunityEdition/wiki/execStatus)| Return the status of an exec-ed process. Return nil if the project is still running. Argument: the process ID returned by exec. |

\
\
**-- Debugging --**
| Primitive name | Quick reference  |
| --- | ---  |
| error | Stop the script due to an error. By convention, the first argument is an error message. |
| halt | Stop the script. Does the same thing as error, but used debugging. |
| beep | Play the default system beep. |
| debugeeTask | Return the task that most recently stopped to an error or halt, or nil. |
| currentTask | Return the currently running task. |
| yield | Yield execution of the current task. |
| resume | Resume execution of the given task. |
| uninterruptedly | Do statements without allowing other tasks to run. |
| noop | Does nothing. Can take any number of arguments, which are ignored. |

\
\
**-- Profiling --**
| Primitive name | Quick reference  |
| --- | ---  |
| startProfileClock | Start the profiling clock. |
| stopProfileClock | Stop the profiling clock. |

\
\
**-- Memory --**
| Primitive name | Quick reference  |
| --- | ---  |
| memStats | Return an array with memory statistics: bytes used, total bytes, plus the object allocations and bytes allocated since the last garbage collection. |
| objectAfter | Return the next object in memory, optionally filtered by classID. Used to enumerate objects. Pass nil to get the first object. Returns nil when there are no more objects. Arguments: previousObject [classID] Ex. objectAfter nil 4 |
| objectReferences | Return an array containing all objects that contain a reference to the argument. |
| replaceObjects | Replace all references to each object in the first argument array with the corresponding object in the second argument array. |
| gc | Garbage collect memory. Reclaim discarded objects and compact the remaining objects. |
| findGarbage | Find garbage objects but don't reclaim them. Used to analyze object memory. |
| isGarbage | Return true if the given object was identified as garbage by findGarbage. Used to analyze object memory. |
| objAddr | Return the current word address of the given object. Used to analyze object memory. |
| objWords | Return the number of words used by the given object. Used to analyze object memory. |

\
\
**-- Module Support --**
| Primitive name | Quick reference  |
| --- | ---  |
| module | Start a new module |
| sessionModule | Return the module object for the current session. |
| consoleModule | Return the module object for the current console. |
| thisModule | Return the module that the current function or method is defined, or returns the session module. |
| topLevelModule | Return the top-level module. |
| setSessionModule | Set the sessionModule and currentModule VM variables to the given module. (Internal) |
| setConsoleModule | Set the consoleModule to the given module. |

\
\
**-- Method Cache --**
| Primitive name | Quick reference  |
| --- | ---  |
| clearMethodCache | Clear the method cache. If a string argument is supplied, clear only the entry for that method/function name. |
| methodCacheStats | Return an array with the method cache size, hits, and misses. |

\
\
**-- StarLogo Support --**
| Primitive name | Quick reference  |
| --- | ---  |
| starLogoDrawPatches | Arguments: patchData, pixelData, rgb |
| starLogoDiffuse1 | Arguments: patchData, width |
| starLogoDiffuse2 | Arguments: patchData, width, factor |

\
\
**-- Graphics: Windows --**
| Primitive name | Quick reference  |
| --- | ---  |
| openWindow | Open the graphics window. Arguments: [width height tryRetinaFlag title] |
| closeWindow | Close the graphics window. |
| clearBuffer | Clear the offscreen window buffer to a color. Ex. clearBuffer (color 255 0 0); flipBuffer |
| showTexture | Draw the given texture. Draw to window buffer if dstTexture is nil. Arguments: dstTexture srcTexture [x y alpha xScale yScale rotationDegrees flip blendMode clipRect] |
| flipBuffer | Flip the onscreen and offscreen window buffers to make changes visible. |
| windowSize | Return an array containing the width and height of the window in logical and physical (high resolution) pixels. |
| setFullScreen | Set full screen mode. Argument: fullScreenFlag |
| setWindowTitle | Set the graphics window title to the given string. |

\
\
**-- Graphics: Textures --**
| Primitive name | Quick reference  |
| --- | ---  |
| createTexture | Create a reference to new texture (a drawing surface in graphics memory). Arguments: width height [fillColor]. Ex. ref = (createTexture 100 100) |
| destroyTexture | Destroy a texture reference. Ex. destroyTexture ref |
| readTexture | Copy the given texture into the given bitmap. Arguments: bitmap texture |
| updateTexture | Update the given texture from the given bitmap. Arguments: texture bitmap |

\
\
**-- Graphics: Drawing --**
| Primitive name | Quick reference  |
| --- | ---  |
| fillRect | Draw a rectangle. Draw to window buffer if textureOrBitmap is nil. Arguments: textureOrBitmap color [x y width height blendMode]. |
| drawBitmap | Draw a bitmap. Draw to window buffer if textureOrBitmap is nil. Arguments: textureOrBitmap srcBitmap [x y alpha blendMode clipRect] |
| warpBitmap | Scaled and/or rotate a bitmap. Arguments: dstBitmap srcBitmap [x y scaleX scaleY rotation] |
| drawLineOnBitmap | Draw a line on a bitmap. Only 1-pixel anti-aliased lines are supported. Arguments: dstBitmap x1 y1 x2 y2 [color lineWidth antiAliasFlag] |

\
\
**-- User Input --**
| Primitive name | Quick reference  |
| --- | ---  |
| nextEvent | Return a dictionary representing the next user input event, or nil if the queue is empty. |
| getClipboard | Return the string from the clipboard, or the empty string if the cliboard is empty. |
| setClipboard | Set the clipboard to the given string. |
| showKeyboard | Show or hide the on-screen keyboard on a touchsceen devices. Argument: true or false. |

\
\
**-- Vector Graphics --**
| Primitive name | Quick reference  |
| --- | ---  |
| vectorFillPath | Fill a path on the given Bitmap. Arguments: bitmap, path, color |
| vectorStrokePath | Stroke a path on the given Bitmap. Arguments: bitmap, path, color [width, jointStyle, capStyle] |

\
\
**-- JPEG --**
| Primitive name | Quick reference  |
| --- | ---  |
| jpegEncode | Encode a bitmap as JPEG and return the binary data. Optional quality setting is 0 to 100. Arguments: bitmap [quality] |
| jpegDecode | Decode JPEG data and return a bitmap. Arguments: jpegData |

\
\
**-- Graphics: Font and Text --**
| Primitive name | Quick reference  |
| --- | ---  |
| drawString | Draw a string on a bitmap. Arguments: bitmap string [color x y] |
| stringWidth | Return the width a string drawn with the current font. Arguments: string |
| fontNames | Return an array of available font names. |
| setFont | Set the font size and name. Arguments: fontName fontSize |
| fontAscent | Return the ascent of the current font (maximum character height above the baseline) |
| fontDescent | Return the descent of the current font (maximum character descent below the baseline) |

\
\
**-- Networking --**
| Primitive name | Quick reference  |
| --- | ---  |
| openClientSocket | Open a new client socket for the given host and port. Arguments: hostName portNumber |
| openServerSocket | Open and return a new server socket. Arguments: portNumber |
| acceptConnection | Accept an incoming connection on a server socket. Return the new connection socket, or nil if there isn't one. Arguments: serverSocket |
| remoteAddress | Return the remote IP address of the given socket. Arguments: aSocket |
| readSocket | Read and return a String (or BinaryData, if isBinary is true) from a socket. Arguments: aSocket [isBinary] |
| writeSocket | Write data to a socket and return the number of bytes written. Arguments: aSocket aStringOrBinaryData |
| closeSocket | Close a socket. Arguments: aSocket |
| socketStatus | Return true if the socket is open, nil otherwise. Arguments: aSocket |

\
\
**-- Sound --**
| Primitive name | Quick reference  |
| --- | ---  |
| openAudio | Open the audio output driver. The optional frameCount argument is the number of stereo or mono samples (frames) to buffer, a power of 2 between 256 and 8192. Output is mono unless optional stereoFlag argument is true. Arguments: [frameCount stereoFlag] |
| closeAudio | Close the audio output driver. |
| samplesNeeded | Return the number of stereo or mono samples (frames) needed. Zero if there's is no room in the buffer. |
| writeSamples | Write sound samples (an array of signed, 16-bit integers). If stereo, left and right channels are interleaved. Arguments: sampleArray |
| fft | Return the Fast Fourier Transform (FFT) of an audio buffer. The argument must be an Array of Integers or Floats whose size is a power of 2. |
| generateNoteSamples | Generate samples for a sampled instrument note. Arguements: aNotePlayer sampleArray |
| sendMIDI | Send a MIDI 2 or 3 byte MIDI message. Arguments: byte1 byte2 [byte3] |
| startSpeech | On platforms that suppot text-to-speech, speak the given text with the given voice and rate. Return the speech process id. Arguments: text voiceName |
| stopSpeech | Stop the speech with the given speech process id. |
| startAudioInput | Start audio input. Arguments: [bufferSize sampleRate] |
| stopAudioInput | Stop audio input. |
| readAudioInput | Return an audio input buffer of integer sound samples in the range -32768 to 32767, or nil if no data is available. |

\
\
**-- Serial Port --**
| Primitive name | Quick reference  |
| --- | ---  |
| listSerialPorts | Return an array of serial port names. |
| openSerialPort | Open a serial port. Return the portID or nil on failure. Arguments: portName, baudRate |
| isOpenSerialPort | Return true if the given serial port is open. Arguments: portID |
| closeSerialPort | Close the given serial port. Arguments: portID |
| readSerialPort | Read data from a serial port. Return a String or BinaryData object or nil. Arguments: portID [binaryFlag] |
| writeSerialPort | Write data to a serial port. Arguments: portID stringOrBinaryData |
| setSerialPortDTR | Set the DTR line of a serial port. Arguments: portID dtrFlag |
| setSerialPortRTS | Set the RTS line of a serial port. Arguments: portID rtsFlag |

\
\
**-- Other --**
| Primitive name | Quick reference  |
| --- | ---  |
| v | Return the value of the given variable. Arguments: variableName . Ex. (var 'varName') |
| noopPrim | Variant of noop.  |
| memDumpWords | Print low level memory related stuffs  |
| memDumpObjects | Print low level memory related stuffs  |
| objData | Return a binary representation of the object. Arguments: object |