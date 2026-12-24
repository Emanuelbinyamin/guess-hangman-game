<div align="center">

# 🪝 guess-hangman-game

### Two-Player Hot-Seat Hangman Built with Blazor Server

![.NET 7](https://img.shields.io/badge/.NET-7.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Blazor Server](https://img.shields.io/badge/Blazor-Server-B697CC?style=for-the-badge&logo=blazor&logoColor=black)
![C#](https://img.shields.io/badge/Language-C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![Players](https://img.shields.io/badge/Mode-2_Player_Hot_Seat-4C74AF?style=for-the-badge)
![Word Length](https://img.shields.io/badge/Length-3_to_8_Letters-4CAF50?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/NuGet_Packages-0-808080?style=for-the-badge)

**Zero database. Zero external packages. Just two players, one screen, an interactive QWERTY keyboard, customizable word lengths, and a typewriter end-screen reveal.**

</div>

---

## 🎯 App Palette & UI Layout

![Header & Footer](https://img.shields.io/badge/Header_%2F_Footer-%23000000-000000?style=flat-square)
![Playfield](https://img.shields.io/badge/Playfield-%23B697CC-B697CC?style=flat-square)
![Side Panel](https://img.shields.io/badge/Side_Panel-%23808080-808080?style=flat-square)
![Action Buttons](https://img.shields.io/badge/Controls-%234CAF50-4CAF50?style=flat-square)
![Lock Button](https://img.shields.io/badge/Lock_Length-%236AE56F-6AE56F?style=flat-square)
![Tries Badge](https://img.shields.io/badge/Tries_Badge-%234C74AF-4C74AF?style=flat-square)

```text
+-----------------------------------------------------------------------+
|                Insert the word  /  Play...!  /  Winner                |
+-----------------------------------------------+-----------------------+
|                                               |                       |
|                _  _  _  _  _                  |  P1: Word Length (3-8)|
|                                               |      [change! Length] |
|          [q][w][e][r][t][y][u][i][o][p]       |                       |
|           [a][s][d][f][g][h][j][k][l]         |  P2: ERRORS:          |
|             [z][x][c][v][b][n][m]             |      [ Stage 0 - 6 ]  |
|                                               |      trys: 0 / 6      |
|        P1: [Del] [OK]   |   End: [Play!]      |                       |
+-----------------------------------------------+-----------------------+
|                          Word guessing game!                          |
+-----------------------------------------------------------------------+
```

---

## 🔄 How a Round Plays Out

```mermaid
flowchart LR
    Start["Open / (default 5 letters)"] --> Pick["Player 1: Choose length 3-8"]
    Pick --> Lock["Click 'change! Length' (unlocks keyboard)"]
    Lock --> Enter["Type secret word using QWERTY, Del, OK"]
    Enter --> Mask["Mask slots as underscores '_'"]
    Mask --> P2["Player 2: Guess a letter"]
    P2 -->|Match| Reveal["Reveal all matching indexes"]
    P2 -->|Miss| Miss["countWrong++ and advance image"]
    Reveal --> WinChk{"countTrue == length?"}
    Miss --> LoseChk{"countWrong == 6?"}
    WinChk -->|No| P2
    LoseChk -->|No| P2
    WinChk -->|Yes| Win["Typewriter: 'winnerrr!' then Play!"]
    LoseChk -->|Yes| Lose["Typewriter: 'losserr!' then Play!"]
    Win --> Reload["location.reload()"]
    Lose --> Reload
```

> [!TIP]
> **First-click note for Player 1:** The QWERTY buttons start disabled until you click **`change! Length`** to lock in your chosen word length (even if you keep the default `5`).

---

## ✨ Features Under the Hood

| Feature | How It Works in `Pages/Index.razor` |
| :--- | :--- |
| **📏 Custom Word Length** | Toggle dropdown (`🔽` / `🔼`) sets `letters = new char[newLength]` for any length from **`3` to `8`** (default `5`), then **`change! Length`** sets `isItemClick = true` to unlock typing and prevent mid-entry resizing. |
| **⌨️ Full QWERTY Keyboard** | 3-row array (`qwertyuiop`, `asdfghjkl`, `zxcvbnm`) rendered as shadowed `60 × 60 px` buttons. Player 1 gets `Del` (disabled at `curLetter == 0`) and `OK` (disabled until filled) with dynamic `no-drop` cursor feedback via `cursor_no_drop()`. |
| **🔒 Duplicate-Guess Guard** | Every guess by Player 2 appends to `pressedLetters`, automatically disabling already-used keys. |
| **🔁 Multi-Position Matching** | On a hit (`wordToGuess.Contains(key)`), a `for` loop scans the entire secret word, filling **every** matching slot and incrementing `countTrue` once per revealed letter. |
| **🖼️ 7-Stage Error Display** | Shows `countWrong / 6` beside `srcswrong[countWrong]`, progressing from stage `0` (`images/myimage (2).jpg`) through `images/hanged1.jpeg`–`hanged6.jpeg`. |
| **✍️ Typewriter End Screen** | `my_msg(...)` prints **`"winnerrr!"`** or **`"losserr!"`** one character every **`200 ms`** using `Task.Run` + `InvokeAsync(StateHasChanged)` (guarded by `is_finished_adding`), hides the word card, and reveals the **Play!** button. |
| **🔄 Clean State Reset** | Clicking **Play!** calls `JSRuntime.InvokeVoidAsync("location.reload")` for an instant fresh round. |

---

## 🚀 Run Locally

Requires only the **.NET 7.0 SDK** — no database or external packages needed.

```bash
git clone [https://github.com/Emanuelbinyamin/guess-hangman-game.git](https://github.com/Emanuelbinyamin/guess-hangman-game.git)
cd guess-hangman-game
dotnet run --project "guess_[hungman]game_Emanuel_only_.csproj"
```

Open the local URL printed in the terminal, pick a word length, click **`change! Length`**, enter your word, and pass the keyboard to Player 2.

---

## 📂 Project Structure

```text
guess-hangman-game/
├── Program.cs                              # Blazor Server host & routing setup
├── App.razor                               # Router + NotFound fallback
├── MainLayout.razor                        # Minimal <main> @Body wrapper
├── _Imports.razor                          # Shared Razor imports
├── guess_[hungman]game_Emanuel_only_.csproj# Target: net7.0
├── guess_[hungman]game_Emanuel_only_.sln   # Visual Studio solution
├── Pages/
│   ├── _Host.cshtml                        # Document shell & blazor.server.js
│   ├── Index.razor                         # Main 2-player game (route: /)
│   └── Trys.razor                          # Earlier 5-letter draft (route: /try)
└── wwwroot/
    ├── css/
    │   ├── Guessing_game.css               # Main game styles & responsive cards
    │   ├── site.css                        # Default Blazor error UI
    │   └── Galery.css                      # Unused legacy stylesheet
    └── images/
        ├── myimage (2).jpg                 # Stage 0 image (0 errors)
        ├── hanged1.jpeg .. hanged6.jpeg    # Error stages 1–6
        └── ...                             # Leftover template images (unused)
```

---

<details>
<summary><b>🛠️ Technical Notes & Known Quirks</b></summary>

> [!WARNING]
> **CSS Case Sensitivity (Linux / macOS):** `Pages/Index.razor` links `css/guessing_game.css` (lowercase), while the file on disk is `wwwroot/css/Guessing_game.css` (capital `G`). It loads fine on Windows, but on Linux/macOS rename the file or update line 2 of `Pages/Index.razor` to match.

> [!NOTE]
> * **Draft route `/try` (`Pages/Trys.razor`):** Kept as an earlier 5-letter prototype — it omits the word-length selector and win replay button, uses `"winnerrrrr"` / `"loserrrr"`, and references a stylesheet (`css/aboutmestyle.css`) not present in this repo.
> * **Render timing on length change:** In `ItemClick(int newLength)`, `SetLetters()` executes right after `await InvokeAsync(StateHasChanged);`, so new slots initialize to underscores right after resizing.
> * **Threading & unused helpers:** `my_msg(...)` uses `Thread.Sleep(200)` inside `Task.Run` (a modern refactor would use `await Task.Delay(200)`). Fields `width_pic_grow`, `winMsg`, `loseMsg`, and method `WidthGrow()` remain unused in `@code`, and `.divtoinfotmationpage` is declared twice in `Guessing_game.css` (the second block overrides the first).
> * **Unused image assets:** `background1.jpg`–`background3.jpg`, `backpic1.jpg`, and `sympson1big.jpg`–`sympson6big.jpg` in `wwwroot/images/` are carried over from earlier shared project assets and are not rendered in this game.

</details>

---

<div align="center">

<sub>Solution: `guess_[hungman]game_Emanuel_only_.sln` · Namespace: `guess__hungman_game_Emanuel_only_` · Target: `net7.0`</sub>

</div>
