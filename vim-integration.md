Install `zdict` somewhere, for example:

```
$ cd ~/tmp
$ python -m venv zdict
$ pip install git+https://github.com/zdict/zdict.git
```

Add the following lines in your `.vimrc`.

```viml
" zdict dictionary
fun! <SID>zdict_lookup()
    if expand("%")=="dict-tmp-5566" | q! | return | endif
    let zdict="~/tmp/zdict/bin/zdict "
    let query=system(zdict . " " . expand("<cword>"))
    bel 20sp dict-tmp-5566
    setl noswapfile buftype=nofile
    silent 0put =query | 1
endfun

" toggle zdict
map <silent><F2> :call <SID>zdict_lookup()<CR>
```

Change the `zdict` variable for different installation path or key mapping (`<F2>`) if needed.