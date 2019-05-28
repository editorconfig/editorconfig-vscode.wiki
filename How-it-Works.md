The EditorConfig extension for VS Code works by leveraging the [VS Code API](https://code.visualstudio.com/api/references/vscode-api) in response to the following scenarios:

- The active [text editor](https://code.visualstudio.com/api/references/vscode-api#TextEditor) receives focus or a [window](https://code.visualstudio.com/api/references/vscode-api#window) receives focus.
   - Apply text editor options received by running [`editorconfig`](https://www.npmjs.com/package/editorconfig) against the file name in question.
      - This must happen every single time, because the `.editorconfig` file could have changed between a blur and focus event.
      - Previous text editor options are restored on blur.
- Pre-save Transformations via [`TextEdit`](https://code.visualstudio.com/api/references/vscode-api#TextEdit).
   - Set end of line.
   - Trim trailing whitespace.
   - Insert final newline.

All other transformations are applied on file save, but not by this extension directly. Instead, the job of EditorConfig is to set the appropriate editor options and let the editor take over from there. As such, VS Code is responsible for applying save transformations that follow.