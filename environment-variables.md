env$('temp')
env$('background_picture')
env$('pandaPath')
env$('returningFromPlugInProc')
env$('name')

04000 ! r: Defaults to be overriden by subproc Developer Settings.proc
setenv('background_picture','[pandaPath]\wallpaper\52H.jpg') ! 52H or 39H ! [pandaPath] only works in env$('background_picture') and it just gets replaced with pandaPath$ after pandaPath$ is set.  (smoke and mirrors)  This is done so that this developer prefernce region can be set at the top of the logic flow
setEnv('path-include','C:\ACS\Dev-5\^resource\')
setEnv('ext-include','.brs')
setenv('keyword-include','include:')
setenv('exe-examDiff','C:\Program Files\ExamDiff Pro\ExamDiff.exe')

env('filename',tmpSourceFile$)