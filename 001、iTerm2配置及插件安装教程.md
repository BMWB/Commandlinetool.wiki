### iTerm2下载与安装

iTerm2官网：https://www.iterm2.com/

### iTerm2美化

1、最终效果预览

<img width="850" alt="8514C0F3-1ADA-4B17-AA19-A80444F7A89D" src="https://user-images.githubusercontent.com/17972497/203857758-255bdec8-7837-4afd-882f-dbc42791dfba.png">

2、将 iTerm2 自带 theme 修改为 Minimal

设置路径：`Preferences-Appearance-General-Theme`

<img width="785" alt="1D61DAEC-2C57-4210-9A49-DD8DD7D257DA" src="https://user-images.githubusercontent.com/17972497/203857824-1d95c5a7-8fea-4b55-be25-ce9220358467.png">

3、下载、导入并选择配色

主题官网：https://draculatheme.com/iterm/

[快速下载](https://github.com/dracula/iterm/archive/master.zip)

激活主题

1. iTerm2 > Preferences > Profiles > Colors Tab
2. Open the Color Presets... drop-down in the bottom right corner
3. Select Import... from the list
4. Select the Dracula.itermcolors file
5. Select the Dracula from Color Presets...

<img width="935" alt="8623D85B-D7D8-4388-BDFE-9AECD84C1E88" src="https://user-images.githubusercontent.com/17972497/203857982-66c40008-da07-43a4-b4c5-c8fe6f463f99.png">

4、设置Status Bar

设置路径：Preferences-Profiles-Session-Status bar-Configure Status Bar
可根据自己的需求，选择要展示得插件

<img width="918" alt="1BBE69EC-7101-4AC6-B8E2-2CBE6FEC2E8A" src="https://user-images.githubusercontent.com/17972497/203858098-68a71d59-4023-4c85-ac2e-2b4ed2ea5d22.png">

<img width="918" alt="034D1369-EBDA-413A-8E0A-5484F6835D5E" src="https://user-images.githubusercontent.com/17972497/203858116-e6d8cf64-5e48-43e0-9dae-21ac02987457.png">

5、安装 iTerm2 Spaceship 主题

主题官网：https://github.com/spaceship-prompt/spaceship-prompt
安装步骤：
1、Clone this repo:

```
git clone https://[github.com/spaceship-prompt/spaceship-prompt.git](http://github.com/spaceship-prompt/spaceship-prompt.git) "$ZSH_CUSTOM/themes/spaceship-prompt" --depth=1

```
2、Symlink spaceship.zsh-theme to your oh-my-zsh custom themes directory:

```
ln -s "$ZSH_CUSTOM/themes/spaceship-prompt/spaceship.zsh-theme" "$ZSH_CUSTOM/themes/spaceship.zsh-theme"
```
3、配置环境变量

Set ZSH_THEME="spaceship" in your .zshrc

```
ZSH_THEME="spaceship"
```
4、重启环境变量

```
source ~/.zshrc
```

