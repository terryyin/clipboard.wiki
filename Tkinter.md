 from tkinter import *
import tkinter
import clipboard


mainform = Tk()
mainform.title("")


Input = Entry(mainform)
Input.grid(row=0, column=0)


def paste(*args):
    var = StringVar()
    var.set(clipboard.paste())
    
    Input.config(textvariable=var)


def copy(*args):
    clipboard.copy(Input.get())

    
def clear(*args):
    var = StringVar()
    var.set('')
    
    Input.config(textvariable=var)


Button1 = Button(mainform, text="Copy", command=copy)
Button1.grid(row=0, column=1)


Button2 = Button(mainform, text="Paste", command=paste)
Button2.grid(row=0, column=2)


Button3 = Button(mainform, text="Clear", command=clear)
Button3.grid(row=0, column=3)


mainform.mainloop()