The TRS-80 Model II may not be the most obscure on the planet, but I think it represents a brief stage where Radio Shack was positioning themselves for a more business-oriented market. The Model II was different from the Model I in almost every way (aside from sharing the same processor), including a backplane for card-based expansion, 4MHz Z80 (instead of the paltry 1.77MHz in the model I), and a large (and power-hungry) 8" Shugart Floppy drive.

![291110123-7806a670-884f-4e98-9ae4-3cadeffa3c16](https://github.com/DiPDoTer/TRS-80-Model-II/assets/153937795/0dc7f1f9-bab3-4eb8-98d5-bd4d4d0c542c)
![disk](https://github.com/DiPDoTer/TRS-80-Model-II/assets/153937795/51f0c008-6153-4462-b9b7-5a6c1b6364a5)

My machine came with many diskettes, but only one working CP/M boot diskette. While it doesn't contain all of the usual CP/M utilities, it does contain ASM (Assembler) and DDT (Dynamic Debug Tool). No higher level languages in sight, I'm afraid.

![dir](https://github.com/DiPDoTer/TRS-80-Model-II/assets/153937795/60f6d7ca-ecad-4944-aa5a-e67dfcf6a456)

I didn't want to use ASM.COM because that would've required me to write the source code using ED.COM, and ED isn't exactly the most user-friendly editor in the world. So, on with the show using DDT instead!

According to Digital Research's CP/M Interface Guide, CP/M creates the typical logical memory blocks of the day, a BOOT (000H), TBASE (0100H) and so on. The size of the TBASE is dependant on how CP/M is configured to use available memory. The CBASE and FBASE are then piled on top. The FBASE is contains the FDOS which we will leverage to print our HELLORLD! to the big screen.

![fdos](https://github.com/DiPDoTer/TRS-80-Model-II/assets/153937795/4289bb82-e094-4335-9d8d-cb21fa81588c)

![2](https://github.com/DiPDoTer/TRS-80-Model-II/assets/153937795/59d87a23-c297-4fc1-b881-c1d31e198e3c)

And here we'll key on the specific function we will use:

![print](https://github.com/DiPDoTer/TRS-80-Model-II/assets/153937795/ce246fb0-5f46-4fa6-af3a-ff22ae69a67b)

Interestingly (at least to me), CP/M DDT (and ASM) display 8080-based instructions, which can be an issue on this Z80. Fortunately in our case, the instructions translate to the appropriate opcodes.

![hex](https://github.com/DiPDoTer/TRS-80-Model-II/assets/153937795/66dfd5ec-655d-42aa-bf04-ed0634568852)

The D register (technical D+E register to contain the 16-bit address) is pointing at 0110H, so we'd better put our string there and end it with a "$".

![text](https://github.com/DiPDoTer/TRS-80-Model-II/assets/153937795/f31e8e67-63db-48ce-bb69-557cd2ba0c10)

Finally, we execute a "GO" to execute code at 0100H...drumroll please...


<img width="674" alt="Screen Shot 2024-03-26 at 11 58 39 AM" src="https://github.com/DiPDoTer/TRS-80-Model-II/assets/153937795/4c4d0f49-ff38-4143-a6b8-648710ed8d9a">

And TADA! HELLORLD! from a TRS-80 Model II running CP/M!

<img width="805" alt="Screen Shot 2024-03-26 at 11 59 12 AM" src="https://github.com/DiPDoTer/TRS-80-Model-II/assets/153937795/f992edb9-7af1-41ac-bb06-94d4be7a7a7c">

:)

