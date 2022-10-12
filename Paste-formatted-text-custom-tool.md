> Instead of this custom tool, you can install the **[pastefromhtml](https://github.com/cetinkaya/pastefromhtml)** plugin which doesn't depend on Pandoc and is able to paste images!  
> https://github.com/cetinkaya/pastefromhtml

Zim doesn't support pasting formatted text from other applications at the moment.

As a workaround, we can use [Pandoc](https://pandoc.org/) to convert the clipboard content to Zim's wiki syntax and insert it in the active note with a Custom Tool, which can be bound to a Key Binding like <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>

## Creating the custom tool

  1. In the menu bar, click <b>Tools</b> &rarr; <b>Custom Tools</b> &rarr; the <b><code>[+]</code></b> on the right
  2. Fill the dialog like this:

<table align="center">
  <tr>
    <th>Edit Custom Tool</th>
  </tr>
  <tr>
    <td>
      <table>
        <tr>
          <td>Name:</td>
          <td><i>Paste from HTML</i></td>
        </tr>
        <tr>
          <td>Description:</td>
          <td><i>Gets the clipboard contents as HTML and converts it to Zim's syntax with Pandoc before inserting it in the note</i></td>
        </tr>
        <tr>
          <td><strong>Command:</strong></td>
          <td>
            <p>🐧 <strong>On Linux:</strong><br>
              <code>sh -c "xclip -selection CLIPBOARD -t text/html -o | pandoc -f html -t zim"</code>
            </p>
            <p>🪟 <strong>On Windows:</strong><br>
              <code>powershell -c '$ofs = "`n"; (((gcb -t h) -join "`n") -split "<!--StartFragment-->|<!--EndFragment-->")[1] | pandoc -f html -t zimwiki'</code>
            </p>
          </td>
        </tr>
      </table>
      <table>
        <tr>
          <td align="right">:black_square_button:</td>
          <td>Command does not modify data</td>
        </tr>
        <tr>
          <td align="right">:ballot_box_with_check:</td>
          <td><strong>Output should replace current selection</strong></td>
        </tr>
        <tr>
          <td align="right">:ballot_box_with_check:</td>
          <td>Show in toolbar</td>
        </tr>
      </table>
    </td>
  </tr>
</table>

### 🐧 Linux setup
Just install the `pandoc` package with your distro's package manager. Make sure the `xclip` command is available on your system as well.
```sh
# Debian, Ubuntu, etc.
$ sudo apt install pandoc xclip

# Arch, Manjaro, etc.
$ sudo pacman -S pandoc xclip
```

### 🪟 Windows setup
Pandoc is available in [winget](https://github.com/microsoft/winget-pkgs), [Scoop](https://scoop.sh/) and [Chocolatey](https://chocolatey.org/):
```powershell
# winget
> winget install pandoc

# Scoop
> scoop install pandoc

# Chocolatey
> choco install pandoc
```

Otherwise, you can install Pandoc by following the instructions on the website:
https://pandoc.org/installing.html

<details><summary><i>Older instructions with a <code>html-to-zim.ps1</code> script</i></summary>
Then, somewhere on your PC, create a file <code>html-to-zim.ps1</code> with this code in it:

```powershell
$ofs = "`n"

$clipboard = Get-Clipboard -TextFormatType Html
$html_fragment = ("$clipboard" -split '<!--StartFragment-->|<!--EndFragment-->')[1]

$html_fragment | pandoc --from html --to zimwiki
```

If it is the first time you're running PowerShell scripts on your system, you might need to change the execution policy by opening a Windows PowerShell session and running
```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

After having Pandoc installed and PowerShell configured to allow running arbitrary scripts, this Custom Tool's command should now be able to run.

~~It's probably possible to reduce this script to a one-liner. That would simplify the setup on Windows.~~ (DONE)
</details>

## Assign a Key Binding to this Custom Tool (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>)

  1. Open the Preferences window (<b>Edit</b> &rarr; <b>Preferences</b> on the menu bar)
  2. Go to the **Key bindings** tab
  3. There is an action for the Custom Tool you just created.
     It's probably the 2nd or 3rd one in the list and the name might look like  
     `<Actions>/custom_tools/paste from html-usercreated`
  4. Double click the **Key Binding** cell (it probably says "Disabled")
  5. Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>
  6. Click OK

### Now test this new Custom Tool:
Copy some formatted text from Writer/Word or the web, then jump back to Zim and try pasting it with either <b>Tools</b> &rarr; <b>Paste from HTML</b> on the menubar, the toolbar button or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>.

The clipboard was converted to Zim's wiki syntax and inserted in the cursor's position!

Now press <kbd>Ctrl</kbd>+<kbd>R</kbd> for Zim to redisplay it as formatted text.