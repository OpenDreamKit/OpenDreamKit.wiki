Math archives
=============

 - [LFX](https://gl.mathhub.info/MMT/LFX) 
   *  git repo: `git@gl.mathhub.info:MMT/LFX.git` 
   *  KWARC person: @JazzPirate
 - [alignments](https://gl.mathhub.info/alignments/Public)
   * git repo: `git@gl.mathhub.info:alignments/Public.git`
 - [ODK/math](https://gl.mathhub.info/ODK/math) Mathematics necessary for alignments
   * git repo: `git@gl.mathhub.info:ODK/math.git`  
   * KWARC person: @JazzPirate
 - [ODK/Sage](https://gl.mathhub.info/ODK/Sage) 
   * git repo: `git@gl.mathhub.info:ODK/Sage.git`
   * lots in `content/`, almost nothing in `sage/`
   * KWARC person: @JazzPirate
 - [ODK/GAP](https://gl.mathhub.info/ODK/GAP) 
   * git repo: `git@gl.mathhub.info:ODK/GAP.git`
   * math: @markuspf
 - [ODK/FindStat](https://gl.mathhub.info/ODK/FindStat) 
   * git repo: `git@gl.mathhub.info:ODK/FindStat.git`
 - [ODK/ODK](https://gl.mathhub.info/ODK/ODK) 
   * git repo: `git@gl.mathhub.info:ODK/ODK.git`
   * KWARC person: @JazzPirate
 - [sage-gap-semantic-interface](https://github.com/nthiery/sage-gap-semantic-interface) direct semantic interface between gap and sage
   * git repo: `https://github.com/nthiery/sage-gap-semantic-interface.git`
   * output here is not directly MMT, but allows to see where there is gap semantic information added (should be MMT semantic, but missing targets)

MMT browser
===========
Available at [odk.mathhub.info/mh/mmt](https://odk.mathhub.info/mh/mmt/)

Support
=======
Available through a [gitter.im forum](https://gitter.im/UniFormal/MMT)

Structure of the math archives
==============================
 - `content/`: one file for each theory, whatever the source
 - `narration/`: narrative structure of where content comes from  (which file, for instance)
 - `relational/`: relational information between theories, which theory includes what
 - `source/`: default folder where MMT tries to find a source

Useful MMT shell commands
=========================

 - `log- backend`
 - `server on 8080`
 - `build ODK/ODK mmt-omdoc`

