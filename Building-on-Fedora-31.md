# Prerequisitions
I have quicklisp installed at `~/.quicklisp/` and SBCL installed at `~/.local/`.
First, make sure you have set `SBCL_HOME` environment variable to `~/.local/lib/sbcl/` so it finds sbcl.core. If you are succesfully using sbcl you have probably set it already. It isn't necessary if you are using your distribution packaged SBCL.
Download latest source release from [releases page](https://github.com/atlas-engineer/next/releases) decompress it and put the contents of the directory at `~/.quicklisp/local-projects/next`

Run
```
sudo dnf install webkit2gtk3-devel -y
```
# Building
```
cd ~/.quicklisp/local-projects/next
make install NEXT_INTERNAL_QUICKLISP=false DESTDIR=/home/<homedir>/.local LISP=/home/<homedir>/.local/bin/sbcl` LISP_FLAGS=
```
If you get problem with asdf loading packages you may enter `(ql:quickload :<PACKAGE>)` and hit 4th restart repeatedly. I had to do it for like 10 packages.

When you see
```
debugger invoked on a UIOP/LISP-BUILD:COMPILE-FILE-ERROR in thread
#<THREAD "main thread" RUNNING {1000520083}>:
  COMPILE-FILE-ERROR while compiling #<CL-SOURCE-FILE "next" "source" "help">

Type HELP for debugger help, or (SB-EXT:EXIT) to exit from SBCL.

restarts (invokable by number or by possibly-abbreviated name):
  0: [RETRY                        ] Retry
                                     compiling #<CL-SOURCE-FILE "next" "source" "help">.
  1: [ACCEPT                       ] Continue, treating
                                     compiling #<CL-SOURCE-FILE "next" "source" "help">
                                     as having been successful.
  2:                                 Retry ASDF operation.
  3: [CLEAR-CONFIGURATION-AND-RETRY] Retry ASDF operation after resetting the
                                     configuration.
  4:                                 Retry ASDF operation.
  5:                                 Retry ASDF operation after resetting the
                                     configuration.
  6: [CONTINUE                     ] Ignore runtime option --eval "(asdf:make :next)".
  7: [ABORT                        ] Skip rest of --eval and --load options.
  8:                                 Skip to toplevel READ/EVAL/PRINT loop.
  9: [EXIT                         ] Exit SBCL (calling #'EXIT, killing the process).

(UIOP/LISP-BUILD:CHECK-LISP-COMPILE-RESULTS NIL T T "~/asdf-action::format-action/" ((#<ASDF/LISP-ACTION:COMPILE-OP > . #<ASDF/LISP-ACTION:CL-SOURCE-FILE "next" "source" "help">)))
   source: (ERROR 'COMPILE-FILE-ERROR :CONTEXT-FORMAT CONTEXT-FORMAT
                  :CONTEXT-ARGUMENTS CONTEXT-ARGUMENTS)
0] 
```
write `(declaim (sb-ext:muffle-conditions warning))` and then `0`.

It should succesfully build now and you can find next binaries in `~/.local/usr/local/bin/` directory.

# How to run from Bash
```
export $(dbus-launch) && ~/.local/usr/local/bin/next
```

# How to run from CL
```lisp
(ql:quickload :cl-ppcre)
(ql:quickload :next)

(defun dbus-launch ()
  (let* ((envs-raw (uiop/run-program:run-program "dbus-launch" :output '(:string :stripped t)))
	 (envs-strings (cl-ppcre:split #\Newline envs-raw))
	 (envs nil))
    (dolist (es envs-strings)
      (pushnew
       (cl-ppcre:split "=" es :limit 2)
       envs))
    (loop for (env val) in envs do
	 (setf (uiop/os:getenv env) val))))

(defun run-next ()
  (dbus-launch)
  (next:start)
```