Some useful tips in no particular order or significance.

### Get vim to fold on Dancer2 route handlers (good for Dancer2 route handlers)
If you use the vim text editor and its subroutine folding feature, you may notice your route handlers may not fold. To get them to fold, add the following line to your `.vimrc` file:

`let g:perl_fold_anonymous_subs = 1`

Be sure to reload any open files to make the change take effect: `source <path_to_.vimrc>`