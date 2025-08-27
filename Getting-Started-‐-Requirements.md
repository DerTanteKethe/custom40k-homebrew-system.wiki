**NewRecruit Data Author Tutorial**  
by Scoots

This document is a culmination of resources from:  
[https://github.com/BSData/catalogue-development/wiki](https://github.com/BSData/catalogue-development/wiki)  
[https://github.com/Kemp-J/NRDataExamples/tree/main/SimpleForce](https://github.com/Kemp-J/NRDataExamples/tree/main/SimpleForce)  
[https://docs.google.com/document/d/1isTexiUbN3CNSxfybQu39sCeMdN7quLVj9MdKI5hDUU/edit?tab=t.0\#heading=h.qegopz96a5wa](https://docs.google.com/document/d/1isTexiUbN3CNSxfybQu39sCeMdN7quLVj9MdKI5hDUU/edit?tab=t.0#heading=h.qegopz96a5wa)  
as well as my own experiences and research on the NewRecruit Discord Server and the BSData Discord Server. If you want to get into creating things for NewRecruit, I strongly recommend joining both of these servers. You can get a lot of help there if you have any questions or need solutions for edge cases.

Prepare your workbench by installing newest versions of:   
**New Recruit Editor** \- here we add and edit all the things we will talk about in this tutorial.  
**New Recruit Builder** \- the end user app, where you can create an army list for playing. We will also use it as a tool to regularly check if our entries and edits actually work as intended.

You can get both Tools here: [https://www.newrecruit.eu/download/](https://www.newrecruit.eu/download/)

To start adding or editing Units, Rules and other things we need a fresh NewRecruit System.  
A NewRecruit System consists of two basic elements:

**System Catalogue** \- which contains the fundamental ruleset and can be considered a rulebook.  
**Faction Catalogue** \- which is specific to each individual army, faction, or race and can be considered a codex or army book.

There is also an optional third element: the **Library Catalogue**. I won’t go into depth about these in this tutorial but Library Catalogues are used to create “libraries” of shared data that can be used by multiple other Faction Catalogues. Entries in Library Catalogues do not appear in the Builder.  
![alt](https://raw.githubusercontent.com/DerTanteKethe/custom40k-homebrew-system/refs/heads/main/assets/wiki/images/catalogues.png)
_System Catalogues have two cogwheels as a symbol. The optional Library Catalogues have a document folder with a cogwheel and the Faction Catalogues an open book as a symbol._

In this tutorial, we will look at both System and Faction Catalogues, though the focus will be on Faction Catalogues, as they require the most work and maintenance, especially when rules or points change later on.  
We will use generic examples, to illustrate each step and also references to the Warhammer 40,000 10th Edition System when appropriate.