'''BambooForest.br''' is a resident, option retain library.  Meaning once it retains all values despite chaining of primary programs.  Here and in [[environment variables]] we are able to store information to be shared between the primary [[Compile.br]] process and [[PlugIns]].  

BambooForest.br hosts a vareity of library functions for PlugIn developers to use.

* fnOpenInAndOut(fileName$*256,&hIn,&hOut; tempFileSuffix$*64)
* fnCloseInAndOut(&hIn,&hOut)
* fnHas(something$*128)
**  ! should be setup before first use by fn_hasInitialScan
**  ! uses local variables: mat hasKey$, mat hasKeyN
*fnHasInitialScan(hisFilename$*256)
**  ! find all mat hasKey$ in [hisFilename$] and be prepared to return how many of each their are
**  ! setup funciton for fn_has
**  ! default to case insensitive  - implement [caseSensitive] to force case sensitivity.
**  ! RETURNS LOCAL VARIABLES:   mat lineNumber
*fnHasKeyAdd(newHasKey$*256)
*fnStripComments$*800(scLine$*800) 
** ! todo: fn_stripComments$ could be better, probably good enough for what it is currently used for
**  ! this function is rough at best
**  !    needs enhancment to handle ! inside quotes
**  !    needs enhancment to handle exclamationColon$
**  ! who cares it doesn't matter !  scLine$=srep$(scLine$,exclamationColon$,'') ! justbecause it'd cause a false negative
*fnReadFileIntoArray(rfaFile$*256,mat rfaLine$)
*fnBackgroundPicture$*256
*fnWriteProc(procName$*64,procLine$*256)
*fnAddOneC(mat add_to$,one$*2048; skip_blanks, skip_dupes)
  ! must dim an array to 0 before you can add a first item
  !    Mat Add_To$ - the array to add One$ item to
  !    One$ - the One$ item to add to Mat Add_To$
  !    skip_Blanks - if =1 than only add One$ if Trim$(One$)<>""
  !    skip_dupes - if =1 than only add One$ if One$ is not yet in Mat Add_To$
  !    This function returns the number of items in the array after any add
fnAddOneN(mat add_to,one; skip_zeros,skip_dupes)
  ! must dim an array to 0 before you can add a first item
  !    Mat Add_To - the array to add One item to
  !    One - the One item to add to Mat Add_To
  !    skip_Zeros - if =1 than only add One if One<>0
  !    skip_dupes - if =1 than only add One if One is not yet in Mat Add_To
  !    This function returns the number of items in the array after any add
fnGetHandle
fnApplyTheme(; disableConScreenOpenDflt)
fnStatus(text$*512)
fnStatusPause
fnStatusClose
fnGetPp(input$*256,&path$,&prog$,&ext$)
  ! Dim Note: Please Dim you Path$ and Prog$ as long as your Input$
  ! Input$: this is what you want parsed...
  !         supported formats:  progam/dir
  !                             program.ext/dir
  !                             dir\program
  !                             dir\program.ext
  !                             dir\dir\program.ext
  ! path$:  the path to the input program (i.e. "S:\acsUB\")
  ! prog$:  the file name (without it's extension) (i.e. "ubmenu")
  ! ext$:   the input progams extension (period included) (i.e. ".wb")

fnGetSetting$*256(key$*256)
env$('pandaPath')
