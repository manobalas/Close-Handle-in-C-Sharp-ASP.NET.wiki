Welcome to the Close-Handle-in-C-Sharp-ASP.NET wiki!

Open a command prompt window with administrative privileges and input the following command:
```Handle64.exe > output.txt```
The tool will then create a list of active processes/handles and write the (huge) outcome into the output.txt file.
Do not close the command prompt, as you will need it again. Open the output.txt file with your favorite text editor and search for a row containing your locked file name. Once you find it, look for the HEX number to the left and write it down: this is the ID of the handle you need to close. Right after that, go up through the file until you reach the parent row, which contains the information about the process which is holding that handle. Again, look for the small HEX number to the left and write it down: this is the ID of the process you’ll need to use in the following step. As a side note: SYSTEM process ID is usually 4, although it could vary in the future.
Go back to the command prompt and try to close the handle by typing the following:
```handle.exe -c <handleID> -p <processID> ```
replacing the placeholders with the values you found in the previous step.
If everything goes correctly, you will fix your problem without killing the process and – more importantly – without having to reboot the system.

That’s it for now: happy “handling”!

Source: https://www.ryadel.com/en/unlock-file-handle-locked-system-active-process-windows/
