The plan for the background section is that it should be a detailed report of all relevant theory behind the LLVM code layout passes. This will require linking many papers, as well as developer posts that explain what changes have been made to relevant passes. The intent is that this theory section is presented chronologically, starting with a detailed explanation of the Pettis-Hansen paper. When specific passes are mentioned in this section, a link to their individual page will be provided. The individual pass page will contain implementation specific details about how the algorithm is used in the pass.

After the general background and algorithms are explained, I think it is a good idea to split into multiple sections, for example having an IR-based code layout changes section, a PGO section, and a link time/ post link time section. This will provide a greater intuition for how code layout changes can be accomplished in LLVM, and the how the code layout changes differ between methods. In all sections, any pass/framework within LLVM that is related to the theory presented will be linked and expanded upon in its own section.

(The citations are currently going to be done following Wikipedia's style, including an in-text citation as well as a hyperlink.

### Introduction to Code Layout (not edited, the writing is not great)
The most important work in the field of code layout positioning was presented in the paper _Profile Guided Code Positioning_ by Karl Pettis and Robert C. Hansen. The algorithms described in this paper lay the foundations on which a significant amount of modern work, and code layout transformations within LLVM are built upon. Karl Pettis and Robert C. Hansen's foundational algorithms will be referred to as the "PH algorithms" throughout this Wiki, and will be expanded upon in a future section. [LINK THE SECTION]

(Bullet list to organize ideas roughly)
* Whay is code layout? 
***
Code layout refers to the ordering of instructions within memory for a given program. It will be shown below that the physical positions of functions, basic blocks, and even individual instructions in a program significantly impacts its execution performance.

* What is the reason for research into code layout? The main motivation for relocating code is the instruction cache access performance. (Maybe explain brief history of I-cache, citing [2]: During the 1980s, I-caches started to emerge as a way to split caches into being either Data or Instruction specific, because the time it took a processor to access either the unified cache or RAM memory was undesirable. Splitting the unified cache improves both access latency and bandwidth for cache accesses[2]). 

* How does the I-cache relate to code layout? Similar to any other cache, the I-cache is limited in size, and can only hold a subset of a program's instructions (assuming a non-trivial program size). If a certain group of instructions are frequently executed in sequence, keeping them close together in the instruction cache allows for fast instruction fetching. 

* Ok, but how does 

However, at this time compiler optimizations were not 








### Temporary Bibliography
[1] https://dl.acm.org/doi/pdf/10.1145/93548.93550
[2] https://www.engineering.iastate.edu/~zzhang/courses/cpre585-f04/reading/smith-csur82-cache.pdf
***
