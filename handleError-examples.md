# handlerError examples

### Example 1
_abort retry ignore_
***
    def testing():
        handle = main.handleError(   # calls the handler function and sets it as a variable to collect the return values
            tableNo=1,               # table item 1, in the look up chart you can see it clearer. lookup.py
            Message="a message",     # The message to be shown
            Detail="a Detail",       # the detail that apears below the message
            Type="abortretryignore", # the type: abortretryignore. returns a 5, 4, or 6, depending on what button is clicked
        )
        if handle == 4: # when the user presses ignor, it returns 4, and sesne if handle is 4, it re-runs the function
            testing()
        if handle == 5: # when the user presses the abort button, it returns 5, and sense if handle is 5, it quits
            quit()
        else:           # if the use clicks the ignore or closes it, it just returns. allowing the script to move on
            return 
    testing()
