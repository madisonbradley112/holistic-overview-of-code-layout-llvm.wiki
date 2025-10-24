The plan for the background section is that it should be a detailed report of all relevant theory behind the LLVM code layout passes. This will require linking many papers, as well as developer posts that explain what changes have been made to relevant passes. The intent is that this theory section is presented chronologically, starting with a detailed explanation of the Pettis-Hansen paper. When specific passes are mentioned in this section, a link to their individual page will be provided. The individual pass page will contain implementation specific details about how the algorithm is used in the pass.

After the general background and algorithms are explained, I think it is a good idea to split into multiple sections, for example having an IR-based code layout changes section, a PGO section, and a link time/ post link time section. This will provide a greater intuition for how code layout changes can be accomplished in LLVM, and the how the code layout changes differ between methods. In all sections, any pass/framework within LLVM that is related to the theory presented will be linked and expanded upon in its own section.

(The citations are currently going to be done following Wikipedia's style, including an in-text citation as well as a hyperlink.

### Introduction to Code Layout 
Arguably the most important work in the field of code layout positioning was presented in the paper _Profile Guided Code Positioning_ by Karl Pettis and Robert C. Hansen. The algorithms described in this paper lay the foundations on which a significant amount of modern work, and code layout transformations within LLVM are built upon. Karl Pettis and Robert C. Hansen's foundational algorithms will be referred to as the "PH algorithms" throughout this Wiki, and will be expanded upon in a future section. [LINK THE SECTION]



### Temporary Bibliography
[1] https://dl.acm.org/doi/pdf/10.1145/93548.93550