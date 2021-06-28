" ========== Mac =============
" 快捷键设置
let mapleader=";"                       " 定义快捷键前缀
map <C-F12>o :vs $MYVIMRC<CR>           " Ctrl-F12, o Open .vimrc
map <C-F12>r :so $MYVIMRC<CR><ESC>      " Ctrl-F12, r Update .vimrc
map <C-kPlus> ]]zz
map <C-kMinus> [[zz
map <C-A> ggvG$
map <C-L> V<C-INSERT>                   " Ctrl-L, copy line
map <A-,> <C-o>                         " backwards
map <A-.> <C-i>                         " forwards
map <C-F3> :NERDTreeToggle<CR>
"nmap <C-J> :bnext<CR>
"nmap <C-K> :bprev<CR>
nmap <leader>dd :%s/\s\+$//<CR>           " delete space
nnoremap <M-F8> :TagbarToggle<CR>
nnoremap <C-F4> :q<CR>

" 粘贴 
nmap <C-V> "*P
imap <C-V> <S-Ins>
nmap <C-S> :w<CR>
imap <C-S> <ESC>:w<CR>a

"当前行向下移动
"nmap <C-J> ddp^
"当前行向上移动
"nmap <C-K> ddkP^

        " autocmd BufWritePost $MYVIMRC source $MYVIMRC   "
        " 保存vimrc时自动source(加入bundle容易卡)
"============== Python 设置 ====================
set pythonhome=c:\ProgramData\Anaconda3\envs\py27_64bits
set pythondll=c:\ProgramData\Anaconda3\envs\py27_64bits\python27.dll
"set pythonhome=c:\ProgramData\Anaconda3
"set pythondll=c:\ProgramData\Anaconda3\python36.dll
let python_highlight_all=1
"nmap <F5> :w<cr>:!python %<cr>

map <F5> :w<CR> :call RunPython()<CR>
function RunPython()
    let mp = &makeprg
    let ef = &errorformat
    let exeFile = expand("%:t")
"    setlocal makeprg=python\ -u
    setlocal makeprg=c:\\ProgramData\\Anaconda3\\python.exe\ -u
    set efm=%C\ %.%#,%A\ \ File\ \"%f\"\\,\ line\ %l%.%#,%Z%[%^\ ]%\\@=%m
    silent make %
    copen
    let &makeprg = mp
    let &errorformat = ef
endfunction



" ========= Vundle ==========
set nocompatible              " be iMproved, required
filetype off                  " required

" set the runtime path to include Vundle and initialize
set rtp+=$VIM/vimfiles/bundle/Vundle.vim
call vundle#begin('$VIM/vimfiles/bundle')   " begin中指定插件安装的路径

" let Vundle manage Vundle, required
Plugin 'VundleVim/Vundle.vim'
Plugin 'scrooloose/nerdtree'
Plugin 'Lokaltog/vim-powerline'
Plugin 'nathanaelkane/vim-indent-guides'    " 显示缩进竖条
Plugin 'derekwyatt/vim-fswitch'             " 切换头文件
Plugin 'majutsushi/tagbar'                   " 
Plugin 'scrooloose/nerdcommenter'           " 注释工具
Plugin 'vim-scripts/DrawIt'                 " ascii工具
Plugin 'kien/ctrlp.vim'
Plugin 'vhda/verilog_systemverilog.vim'

call vundle#end()            " 必须
" filetype plugin indent on    " 必须 加载vim自带和插件相应的语法和文件类型相关脚本
" 忽视插件改变缩进,可以使用以下替代:
filetype plugin on
"
" 简要帮助文档
" :PluginList       - 列出所有已配置的插件
" :PluginInstall    - 安装插件,追加 `!` 用以更新或使用 :PluginUpdate
" :PluginSearch foo - 搜索 foo ; 追加 `!` 清除本地缓存
" :PluginClean      - 清除未使用插件,需要确认; 追加 `!` 自动批准移除未使用插件
"
" 查阅 :h vundle 获取更多细节和wiki以及FAQ
" 将你自己对非插件片段放在这行之后

" ========== General =========
" 通用设置
set nocompatible
set backspace=indent,eol,start
set nu				            " 显示行号

filetype on                     " 开启文件类型侦测
filetype plugin on              " 根据类型加载插件
filetype indent on              " 自适应不同语言的智能缩进

set expandtab                   " 将制表符扩展为空格
set tabstop=4                   " 设置编辑时制表符占用空格数
set shiftwidth=4                " 设置格式化时制表符占用空格数
set softtabstop=4               " 让 vim 处理连续多个空格
set textwidth=0                 " 防止自动换行
set autoindent
set cindent
set cinoptions={0,1s,t0,n-2,p2s,(03s,=.5s,>1s,=1s,:1s
set ignorecase                  " 搜索时忽略大小写

"  Gvim中文菜单乱码解决方案
" 设置文件编码格式
set encoding=utf-8              " vim内部使用的字符编码方式, 不影响外部文件编码
set fileencodings=utf-8,chinese,gbk,gb18030,gk2312,latin-1 "按此顺序逐一检查打开文件 
" if has("win32")               " fileencoding决定文件保存时的编码
"     set fileencoding=chinese
" else
"     set fileencoding=utf-8
" endif
set fileformat=unix             " 解决^M

" 解决菜单乱码
source $VIMRUNTIME/delmenu.vim
source $VIMRUNTIME/menu.vim

language messages zh_CN.utf-8   " 解决consle提示信息输出乱码
set helplang=cn

" 字体
set guifont=Inziu\ IosevkaCC\ SC:h13:w6.4
"set guifont=Courier\ New:h12
"set guifont=Consolas:h15
" ============= IDE设置 =================

" 颜色
colorscheme desert

" 没有工具栏
" set guioptions-=T     "
" set go=                 " 设置guioptions全部没有
" 禁止光标闪烁
set gcr=a:block-blinkon0

" 显示光标当前位置
set ruler
set cursorline
set cursorcolumn
set hlsearch            " 高亮搜索结果
set nowrap              " 禁止折行

" 状态栏插件powerline
let g:Powerline_colorscheme='solarized256'

" NERDTree
map <F3> :NERDTreeMirror<CR>
map <F3> :NERDTreeToggle<CR>

" 语法高亮
syntax enable
syntax on               " 允许用指定语法高亮配色方案替换默认方案

" 代码折叠
set foldmethod=syntax
set nofoldenable

" ============= indent Guides 设置 =================
let g:indent_guides_enable_on_vim_startup=1 " 随 vim 自启动
let g:indent_guides_start_level=2 " 从第二层开始可视化显示缩进
let g:indent_guides_guide_size=1 " 色块宽度
:nmap <silent> <Leader>i <Plug>IndentGuidesToggle " 快捷键 i 开/关缩进可视化

" ============= vim-fswitch 设置 =================
nmap <silent> <Leader>sw :FSHere<cr>        " ;sw 切换头文件和c文件

" ============= ctags 设置 =======================
nmap <silent> <Leader>ct :!ctags -R --c++-kinds=+p+l+x+c+d+e+f+g+m+n+s+t+u+v --fields=+liaS --extra=+q --language-force=c++<CR>
" 设置 tagbar 子窗口的位置出现在主编辑区的左边 
let tagbar_left=1 
" 设置显示／隐藏标签列表子窗口的快捷键。速记：identifier list by tag
nnoremap <Leader>ilt :TagbarToggle<CR> 
" 设置标签子窗口的宽度 
let tagbar_width=32 
" tagbar 子窗口中不显示冗余帮助信息 
let g:tagbar_compact=1
" 设置 ctags 对哪些代码标识符生成标签
let g:tagbar_type_cpp = {
    \ 'kinds' : [
         \ 'c:classes:0:1',
         \ 'd:macros:0:1',
         \ 'e:enumerators:0:0', 
         \ 'f:functions:0:1',
         \ 'g:enumeration:0:1',
         \ 'l:local:0:1',
         \ 'm:members:0:1',
         \ 'n:namespaces:0:1',
         \ 'p:functions_prototypes:0:1',
         \ 's:structs:0:1',
         \ 't:typedefs:0:1',
         \ 'u:unions:0:1',
         \ 'v:global:0:1',
         \ 'x:external:0:1'
     \ ],
     \ 'sro'        : '::',
     \ 'kind2scope' : {
         \ 'g' : 'enum',
         \ 'n' : 'namespace',
         \ 'c' : 'class',
         \ 's' : 'struct',
         \ 'u' : 'union'
     \ },
     \ 'scope2kind' : {
         \ 'enum'      : 'g',
         \ 'namespace' : 'n',
         \ 'class'     : 'c',
         \ 'struct'    : 's',
         \ 'union'     : 'u'
     \ }
\ }
" 正向遍历同名标签
nmap <Leader>tn :tnext<CR>
" 反向遍历同名标签
nmap <Leader>tp :tprevious<CR>



" ============= 风格自动修复 ===================
map <F8> :w<CR> :call AutoStyle()<CR>
function AutoStyle()
    iasdf
endfunction

" ============= Verilog =======================
source $VIMRUNTIME/verilog.vim.rc