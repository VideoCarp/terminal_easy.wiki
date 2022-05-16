Welcome to the terminal_easy wiki!

![See use](https://user-images.githubusercontent.com/66365570/168571710-ccc61b38-1100-4062-8b37-0e8c9325ccca.mp4)

# Basics
After installing properly (instructions are in README.md), use `import terminal_easy` to import the package.
Now, you have successfully imported the library.

# Dictionaries
`terminal_easy` includes `dicts`. This is a collection of dictionaries with useful ANSI codes. For example,
`colours`. `colours` has many colours as its name suggests, such as red, green, yellow, blue, purple, cyan and white.
There is also `background` (another dictionary) which has the same colours but it applies to the background instead.
Importantly, there is `reset`. This is in `terminal_easy` and it can be used as a single value.
For example,
```py
print(f'{colours["green"}This is in green!{reset}This is default.')
print(f'{background["blue"]{colours["yellow']This is yellow on top of blue!{reset}And this is default.')
```
You can look at the file `dicts.py`. It's made as readable as possible.
You can also do other things on the text. For example, underline it, reverse its colours or make it bold.
This is done with the `text` dictionary.
For example,
```py
print(f'{text["bold"]This is bold.{reset}{text["underline"]This is underlined.{reset}')
```
`"reverse"` works similarly.

# Variables and functions

## Variables
terminal_easy makes available a `reset` variable. This holds the ANSI sequence to reset the colour and properties of the text.

## Functions
terminal_easy has many functions.  
### `clear(system: bool=False) -> None | Exception`
Clears the terminal.  
    `system: bool` whether or not to clear the terminal using shell commands `cls` or `clear`.  
    Returns `None` if clearing has been successful. Otherwise, an exception is returned.  

### `write(text: str)`
`print`s a string without a newline. Behaviour more predictable than `stdout.write`  

### `emptyln(line: str)`
Empties the current line, given its contents.  
    For example,  
    ```py
    from time import sleep
    msg = 'This should get deleted in one second.'
    print(msg) # This should get deleted in one second.
    sleep(1) # String should show for another second.
    emptyln(msg) # The string has been deleted. No output.
    ```

### `update_progress(by: int=1)`
Use this to update progress, when working with `progress`.  
    For example,  
    ```py
    async def main():
        for _ in range(100):
            update_progress()
            await async_sleep(0.01)
    ```
    The `by` parameter can be read as 'by how much is this progressing?'  

### `progress(task: async_function, loadmessage: str, suffix: str, afterwards: str)`
Use this to create a progress tracker for your users.  
    `task: async_function`: what function does the task you want to track the progression of,
    and what function updates the progress?  
    `loadmessage: str`: what should be displayed before your progression is tracked?  
    `suffix: str`: what should be displayed after the progression number? For example, if given '%', you'll see *x*%.  
    `afterwards: str`: what should be shown after the progression has been shown?  
  
    Please note that only `task` is a required argument. The default values are:  

    ```
    loadmessage='Loading..\n'
    suffix='%'
    afterwards='\n'
    ```
