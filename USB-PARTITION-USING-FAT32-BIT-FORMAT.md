# gpt vs mbr partition

 MBR can only handle four primary partitions and 2TB of HDD space. GPT has no partition limit, so you can have ten partitions if you want.

# How To Fix USB Drive Showing Wrong Size

[usb partition](https://helpdeskgeek.com/help-desk/format-usb-flash-drives-showing-the-wrong-capacity-the-easy-way/#:~:text=If%20your%20USB%20drive%20is,hundred%20MBs%20available%20on%20it.)

# Fix An Incorrect Size USB Drive Using Command Prompt

1. Command Prompt, right-click on it when you see it in the results, and select Run as administrator.
2. **diskpart** //to view all the disks attached to your computer //
3. **list disk** 
4. **select disk N **// here N is the example //
5. **clean**
6. **create partition primary**
7. **format fs=fat32 quick** // to format to 32 bit . if not working try using GUI.