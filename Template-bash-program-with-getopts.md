```bash
#!/bin/sh

# Credit: https://stackoverflow.com/questions/192249/how-do-i-parse-command-line-arguments-in-bash

# A POSIX variable
OPTIND=1         # Reset in case getopts has been used previously in the shell.

# Initialize internal script variables:
option=0
verbose=0

show_help(){
    echo "
A description of the program

Usage:
    program -ohv

Options:
    -o    Option.

    -v    Verbose.

    -h    Help.
"
}

while getopts "hvo" opt; do
    case "$opt" in
    h|\?)
        show_help
        exit 0
        ;;
    v)
        verbose=1
        ;;
    o)
        option=1
        ;;
    esac
done

if [ ${verbose} == 0 ]
then
    echo "option: $option"
fi

```