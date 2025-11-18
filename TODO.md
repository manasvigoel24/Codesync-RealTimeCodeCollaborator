# TODO: Implement Interactive Input for JDoodle Compiler

## Backend Changes
- [x] Update `/compile` endpoint in `server/index.js` to accept `stdin` in request body and pass it to JDoodle API.

## Frontend Changes
- [x] Add input detection function in `client/src/components/EditorPage.js` to check if code contains input statements (e.g., `input(` for Python, `cin` for C++, `scanf` for C).
- [x] Add state for stdin input and show a small input box in the compile window when input is detected.
- [x] Modify `runCode` function to collect stdin if needed and send in compile request.
- [x] Update output display to show results correctly.

## Testing
- [ ] Test with code that requires input to ensure stdin is sent and output is correct.
- [ ] Test with code that doesn't require input to ensure no input box appears.
