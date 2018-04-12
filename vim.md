# Vim

Vim에 대해서 문서 정리합니다.

## Package Manager

여러가지가 있지만, 가장 많이 사용하는 vim-plug 를 사용합니다.

## OSX에서 vim-plug 설치방법

```bash
curl -fLo ~/.local/share/nvim/site/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

그 다음에는 `~/.vimrc` 파일을 열고 맨 앞에 다음과 같이 입력합니다. 다음은 예시로 vim-go를 설치해보았습니다.

```vim
call plug#begin('~/.vim/plugged')

Plug 'fatih/vim-go', { 'do': ':GoUpdateBinaries' }

call plug#end()
```

추가되는 모든 플러그인은 `plug#begin`과 `plug#end`사이에 넣어줍니다.

그리고 esc키를 누른다음에 `:w`를 눌러 저장한 후, `:PlugInstall`명령어를 입력하여 플러그인을 설치합니다.

## 추천프로그램

- [Vimium](https://github.com/philc/vimium) : Chrome에서 Vim 명령어를 사용할 수 있도록 합니다.
