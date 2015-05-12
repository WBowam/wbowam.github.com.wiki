Date: 2015-05-12   
Title: 让Vim自动编译lessc > css  
Tags: Vim   
Category: IT   

#### 将下列代码放到`.vimrc`即可
```
" Less compile
autocmd FileWritePost,BufWritePost *.less :call LessCSSCompress()
function! LessCSSCompress()
  let cwd = expand('<afile>:p:h')
  let name = expand('<afile>:t:r')
  if (executable('lessc'))
    cal system('lessc '.cwd.'/'.name.'.less > '.cwd.'/'.name.'.css &')
  endif
endfunction
```