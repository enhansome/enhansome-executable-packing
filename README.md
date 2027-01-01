# Awesome Executable Packing with stars

> A curated list of resources related to executable packing (including Portable Executable, Executable and Linkable Format and others) containing references to books, papers, blog posts, and other written resources but also packers and tools for detecting packers and unpacking executables.

*Packing* is the action of modifying an executable in a way that does not modify its purpose. It is generally one or a combination of the following operations:

* bundling: makes a single executable with multiple files
* compression: compresses the executable to reduce its original size
* encoding: obfuscates the executable by encoding it
* encryption: obfuscates the executable by encrypting it
* mutation: alters the executable's code so that it uses a modifided instruction set and architecture (e.g. using oligomorphism)
* protection: makes the reversing of the executable harder (i.e. using anti-debugging, anti-tampering or other tricks)
* virtualization: embeds a virtual machine that allows to virtualize executable's instructions

## Contents

* [:books: Literature](#books-literature)
  * [Documentation](#documentation)
  * [Scientific Research](#scientific-research)
* [:bookmark\_tabs: Datasets](#bookmark_tabs-datasets)
* [:package: Packers](#package-packers)
  * [After 2010](#after-2010)
  * [Between 2000 and 2010](#between-2000-and-2010)
  * [Before 2000](#before-2000)
* [:wrench: Tools](#wrench-tools)

## :books: Literature

### Documentation

* :earth\_americas: [Awesome LLVM security](https://github.com/gmh5225/awesome-llvm-security) ⭐ 903 | 🐛 0 | 📅 2026-12-30
* :earth\_americas: [Mach-O file format reference](https://github.com/aidansteele/osx-abi-macho-file-format-reference) ⭐ 887 | 🐛 2 | 📅 2024-10-13
* :earth\_americas: [OllyDbg OEP finder scripts](https://github.com/dubuqingfeng/ollydbg-script) ⚠️ Archived
* :pushpin: [Writing a simple PE packer in detail](https://github.com/levanvn/Packer_Simple-1) ⭐ 16 | 🐛 0 | 🌐 C++ | 📅 2019-03-08
* :pushpin: [Packer detection tool evaluation](https://github.com/FFRI/PackerDetectionToolEvaluation) ⭐ 14 | 🐛 0 | 🌐 Python | 📅 2021-03-24
* :earth\_americas: [a.out (FreeBSD manual pages)](https://www.freebsd.org/cgi/man.cgi?a.out\(5\))
* :earth\_americas: [A.out binary format](https://wiki.osdev.org/A.out)
* :earth\_americas: [About anti-debug tricks](https://anti-debug.checkpoint.com)
* :bar\_chart: [Android packers: Separating from the pack](https://www.fortiguard.com/events/759/2014-06-12-android-packers-separating-from-the-pack)
* :pushpin: [Anti debugging protection techniques with examples](https://www.apriorit.com/dev-blog/367-anti-reverse-engineering-protection-techniques-to-use-before-releasing-software)
* :notebook: [Anti-unpacker tricks](https://pferrie.tripod.com/papers/unpackers.pdf)
* :page\_facing\_up: [Anti-unpacker tricks - Part 14 (and previous parts)](https://www.virusbulletin.com/virusbulletin/2010/11/anti-unpacker-tricks-part-fourteen/)
* :bar\_chart: [API deobfuscator: Resolving obfuscated API functions in modern packers](https://www.blackhat.com/docs/us-15/materials/us-15-Choi-API-Deobfuscator-Resolving-Obfuscated-API-Functions-In-Modern-Packers.pdf)
* :earth\_americas: [Armouring the ELF: Binary encryption on the UNIX platform](https://phrack.org/issues/58/5)
* :green\_book: [The art of memory forensics: Detecting malware and threats in Windows, Linux, and mac memory](https://www.oreilly.com/library/view/the-art-of/9781118824993)
* :bar\_chart: [The art of unpacking](https://www.blackhat.com/presentations/bh-usa-07/Yason/Whitepaper/bh-usa-07-yason-WP.pdf)
* :earth\_americas: [Awesome executable packing](https://github.com/packing-box/awesome-executable-packing)
* :pushpin: [Cloak and dagger: Unpacking hidden malware attacks](https://symantec-enterprise-blogs.security.com/blogs/expert-perspectives/unpacking-hidden-malware-attacks)
* :book: [Cluster analysis](https://en.wikipedia.org/w/index.php?title=Cluster_analysis\&oldid=1148034400)
* :earth\_americas: [Clustering algorithms](https://developers.google.com/machine-learning/clustering/clustering-algorithms)
* :earth\_americas: [COM binary format](https://wiki.osdev.org/COM)
* :earth\_americas: [Common object file format (COFF)](https://wiki.osdev.org/COFF)
* :earth\_americas: [Comparison of executable file formats](https://en.wikipedia.org/wiki/Comparison_of_executable_file_formats)
* :newspaper: [A complexity measure](https://ieeexplore.ieee.org/document/1702388/)
* :newspaper: [Cyclomatic complexity density and software maintenance productivity](https://ieeexplore.ieee.org/document/106988)
* :bar\_chart: [Dealing with virtualization packers](https://2008.caro.org/program/dealing-with-virtualization-packers)
* :earth\_americas: [Defacto2](https://defacto2.net/g/defacto2net)
* :newspaper: [Do we need hundreds of classiﬁers to solve real world classiﬁcation problems?](https://jmlr.org/papers/v15/delgado14a.html)
* :bar\_chart: [Dynamic binary analysis and obfuscated codes](https://triton.quarkslab.com/files/sthack2016-rthomas-jsalwan.pdf)
* :earth\_americas: [elf (FreeBSD manual pages)](https://www.freebsd.org/cgi/man.cgi?elf\(5\))
* :pushpin: [Entropy and the distinctive signs of packer PE files](https://n10info.blogspot.com/2014/06/entropy-and-distinctive-signs-of-packed.html)
* :notebook: [Evading machine learning malware detection](https://www.blackhat.com/us-17/briefings.html#bot-vs.-bot-for-evading-machine-learning-malware-detection)
* :earth\_americas: [Executable and linkable format (ELF)](https://wiki.osdev.org/ELF)
* :clipboard: [Executable and linking format (ELF) specification](https://refspecs.linuxfoundation.org/elf/elf.pdf)
* :earth\_americas: [Executable file formats](https://docs.fileformat.com/executable)
* :pushpin: [Explained: Packer, crypter, and protector](https://www.threatdown.com/blog/explained-packer-crypter-and-protector/)
* :earth\_americas: [FatELF: Universal binaries for Linux (HALTED)](https://icculus.org/fatelf)
* :newspaper: [Feature selection: A data perspective](https://dl.acm.org/doi/10.1145/3136625)
* :notebook: [Gunpack: Un outil générique d'unpacking de malwares](https://www.sstic.org/2016/presentation/gunpack/)
* :newspaper: [How to use t-SNE effectively](https://distill.pub/2016/misread-tsne)
* :clipboard: [Hyperion: Implementation of a PE-Crypter](https://www.exploit-db.com/docs/english/18849-hyperion-implementation-of-a-pe-crypter.pdf)
* :scroll: [Implementing your own generic unpacker](https://gsec.hitb.org/sg2015/sessions/session-001)
* :earth\_americas: [Learn symbolic execution and angr](https://tyeyeah.github.io/2020/03/05/2020-03-05-Learn-Symbolic-Execution-and-angr/)
* :bar\_chart: [LIEF: Library to instrument executable formats](https://www.romainthomas.fr/publication/lief/17-04-cybersecurity-frjp-LIEF.pdf)
* :pushpin: [Mach-O - A look at apple executable files](https://redmaple.tech/blogs/macho-files)
* :bar\_chart: [Mach-O internals](https://yossarian.net/res/pub/macho-internals/macho-internals.pdf)
* :book: [Machine learning](https://en.wikipedia.org/w/index.php?title=Machine_learning\&oldid=1148293340)
* :pushpin: [Making our own executable packer](https://fasterthanli.me/series/making-our-own-executable-packer)
* :earth\_americas: [The malware analyst's guide to aPLib decompression](https://infocon.org/mirrors/vx%20underground%20-%202025%20June/Papers/Malware%20Defense/Malware%20Analysis/2021/2021-01-08%20-%20The%20malware%20analyst%E2%80%99s%20guide%20to%20aPLib%20decompression.pdf)
* :newspaper: [The matthews correlation coefficient (MCC) should replace the ROC AUC as the standard metric for assessing binary classification](https://doi.org/10.1186/s13040-023-00322-4)
* :clipboard: [Microsoft portable executable and common object file format specification](https://www.skyfree.org/linux/references/coff.pdf)
* :earth\_americas: [MITRE ATT\&CK | T1027.002 | obfuscated files or information: Software packing - Enterprise](https://attack.mitre.org/techniques/T1027/002)
* :earth\_americas: [MITRE ATT\&CK | T1406.002 | obfuscated files or information: Software packing - Mobile](https://attack.mitre.org/techniques/T1406/002)
* :earth\_americas: [MZ disk operating system (DOS)](https://wiki.osdev.org/MZ)
* :bar\_chart: [NotPacked++: Evading static packing detection](https://www.blackhat.com/eu-24/arsenal/schedule/index.html?1#notpacked-evading-static-packing-detection-42187)
* :bookmark: [On the worst-case complexity of timsort](https://arxiv.org/abs/1805.08612)
* :scroll: [One packer to rule them all: Empirical identification, comparison and circumvention of current antivirus detection techniques](https://www.blackhat.com/docs/us-14/materials/us-14-Mesbahi-One-Packer-To-Rule-Them-All.pdf)
* :bar\_chart: [One packer to rule them all: Empirical identification, comparison and circumvention of current antivirus detection techniques](https://www.blackhat.com/docs/us-14/materials/us-14-Mesbahi-One-Packer-To-Rule-Them-All-WP.pdf)
* :newspaper: [Packer analysis report debugging and unpacking the NsPack 3.4 and 3.7 packer](https://www.sans.org/reading-room/whitepapers/malicious/packer-analysis-report-debugging-unpacking-nspack-34-37-packer-33428)
* :page\_facing\_up: [Packers](https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/corkami/packers.pdf)
* :pushpin: [Packers/Protectors for Linux](https://reverseengineering.stackexchange.com/questions/3184/packers-protectors-for-linux)
* :bar\_chart: [Packing-box: Breaking detectors & visualizing packing](https://www.blackhat.com/eu-23/arsenal/schedule/index.html#packing-box-breaking-detectors--visualizing-packing-35678)
* :bar\_chart: [Packing-box: Improving detection of executable packing](https://www.blackhat.com/eu-24/arsenal/schedule/index.html?2#packing-box-improving-detection-of-executable-packing-41931)
* :bar\_chart: [Packing-box: Playing with executable packing](https://blackhat.com/eu-22/arsenal/schedule/index.html#packing-box-playing-with-executable-packing-29054)
* :pushpin: [Parsing mach-O files](https://lowlevelbits.org/parsing-mach-o-files)
* :green\_book: [Pattern recognition and machine learning (Information science and statistics)](https://dl.acm.org/doi/10.5555/1162264)
* :earth\_americas: [PE format - Win32 apps](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format)
* :scroll: [PinDemonium: A DBI-based generic unpacker for Windows executables](https://www.blackhat.com/docs/us-16/materials/us-16-Mariani-Pindemonium-A-Dbi-Based-Generic-Unpacker-For-Windows-Executables-wp.pdf)
* :earth\_americas: [Portable executable (PE)](https://wiki.osdev.org/PE)
* :green\_book: [Practical malware analysis: The hands-on guide to dissecting malicious software](https://www.oreilly.com/library/view/practical-malware-analysis/9781593272906)
* :pushpin: [ProtectMyTooling - Don't detect tools, detect techniques](https://mgeeky.tech/protectmytooling)
* :bar\_chart: [Qualitative and quantitative evaluation of software packers](http://webdiis.unizar.es/~ricardo/files/slides/industrial/slides_NcN-15.pdf)
* :bar\_chart: [Reverse engineering malware: Binary obfuscation and protection](https://www.cse.tkk.fi/fi/opinnot/T-110.6220/2014_Reverse_Engineering_Malware_AND_Mobile_Platform_Security_AND_Software_Security/luennot-files/Binary%20Obfuscation%20and%20Protection.pdf)
* :bar\_chart: [Runtime packers testing experiences](https://www.av-test.org/fileadmin/pdf/publications/caro_2008_avtest_presentation_runtime_packer_testing_experiences.pdf)
* :bar\_chart: [Runtime packers: The hidden problem?](https://www.blackhat.com/presentations/bh-usa-06/BH-US-06-Morgenstern.pdf)
* :newspaper: [Standards and policies on packer use](http://pferrie.epizy.com/papers/con2010.htm)
* :green\_book: Surreptitious software: Obfuscation, watermarking, and tamperproofing for software protection
* :bookmark: [A survey of dimensionality reduction techniques](https://arxiv.org/abs/1403.2877)
* :bar\_chart: [TitanMist: Your first step to reversing nirvana](https://media.blackhat.com/bh-us-10/whitepapers/Vuksan_Pericin/BlackHat-USA-2010-Vuksan-Pericin-TitanMist-wp.pdf)
* :pushpin: [Tuts 4 you - UnPackMe (.NET)](https://forum.tuts4you.com/forum/155-unpackme-net)
* :pushpin: [Tuts 4 you | unpackme](https://forum.tuts4you.com/forum/147-unpackme)
* :green\_book: [The "Ultimate" anti-debugging reference](https://pferrie.epizy.com/papers/antidebug.pdf)
* :page\_facing\_up: [Unpacking binary 101](https://sam0x90.blog/2020/06/06/unpacking-binary-101/)
* :pushpin: [Unpacking the potential of "Packing box"](https://medium.com/@elniak/unpacking-the-potential-of-packing-box-dfd765609233)
* :pushpin: [Unpacking, reversing, patching](https://www.infosecinstitute.com/resources/reverse-engineering/unpacking-reversing-patching)
* :bar\_chart: [Virtual machine obfuscation](https://compil2019.minesparis.psl.eu/wp-content/uploads/2019/02/BeatriceCreusillet-Obfuscation-quarkslab.pdf)
* :bar\_chart: [WaveAtlas: Surfing through the landscape of current malware packers](https://www.virusbulletin.com/virusbulletin/2016/12/vb2015-paper-waveatlas-surfing-through-landscape-current-malware-packers/)
* :bar\_chart: [We can still crack you! General unpacking method for Android Packer (NO ROOT)](https://www.blackhat.com/asia-15/briefings.html#we-can-still-crack-you-general-unpacking-method-for-android-packer-no-root)
* :bar\_chart: [When malware is packing heat](https://www.eurecom.fr/publication/5372)
* :clipboard: [Win32 portable executable packing uncovered](https://securitylabs.websense.com/content/Assets/HistoryofPackingTechnology.pdf)
* :pushpin: [Writing a packer](https://dr4k0nia.github.io/posts/Writing-a-Packer)
* :pushpin: [Writing a PE packer](https://wirediver.com/tutorial-writing-a-pe-packer-part-1/)
* :earth\_americas: [x86 disassembly/Windows executable files](https://en.wikibooks.org/wiki/X86_Disassembly/Windows_Executable_Files)
* :earth\_americas: [YARA - The pattern matching swiss knife for malware researchers.](https://virustotal.github.io/yara)

<p align="center"><a href="#top"><img src="https://img.shields.io/badge/Back%20to%20top--lightgrey?style=social" alt="Back to top" height="20"/></a></p>

### Scientific Research

* :newspaper: [2-SPIFF: A 2-stage packer identification method based on function call graph and file attributes](https://link.springer.com/article/10.1007/s10489-021-02347-w) (December 2021)  :star:
* :newspaper: [Absent extreme learning machine algorithm with application to packed executable identification](https://link.springer.com/article/10.1007%2Fs00521-014-1558-4) (January 2016)
* :newspaper: [An accurate packer identification method using support vector machine](https://www.jstage.jst.go.jp/article/transfun/E97.A/1/E97.A_253/_article) (January 2014)
* :notebook: [Adaptive unpacking of Android Apps](https://ieeexplore.ieee.org/document/7985676) (May 2017)
* :mortar\_board: Advanced feature engineering for static detection of executable packing (June 2024)  :star:
* :newspaper: [Advanced preprocessing of binary executable files and its usage in retargetable decompilation](https://www.fit.vut.cz/research/publication/10531) (December 2014)
* :newspaper: [Adversarial attacks against Windows PE malware detection: A survey of the state-of-the-art](https://linkinghub.elsevier.com/retrieve/pii/S0167404823000445) (May 2023)  :star:
* :newspaper: [Adversarial EXEmples: A survey and experimental evaluation of practical attacks on machine learning for windows malware detection](https://dl.acm.org/doi/10.1145/3473039) (September 2021)  :star:
* :mortar\_board: [Adversarial learning on static detection techniques for executable packing](https://dial.uclouvain.be/memoire/ucl/object/thesis:40178) (June 2023)  :star:
* :notebook: [Adversarial malware binaries: Evading deep learning for malware detection in executables](https://ieeexplore.ieee.org/document/8553214) (September 2018)  :star:
* :mortar\_board: [Adversarial tool for breaking static detection of executable packing](https://dial.uclouvain.be/memoire/ucl/en/object/thesis%3A48691) (August 2024)  :star:
* :notebook: [Adversarially robust assembly language model for packed executables detection](https://dl.acm.org/doi/10.1145/3719027.3765157) (November 2025)  :star:
* :newspaper: [All-in-one framework for detection, unpacking, and verification for malware analysis](https://onlinelibrary.wiley.com/doi/10.1155/2019/5278137) (January 2019)
* :newspaper: [Analysis of machine learning approaches to packing detection](https://www.sciencedirect.com/science/article/pii/S0167404823004467) (October 2023)  :star:
* :newspaper: [Anti-emulation trends in modern packers: A survey on the evolution of anti-emulation techniques in UPA packers](https://link.springer.com/article/10.1007/s11416-017-0291-9) (May 2018)
* :newspaper: [API-MalDetect: Automated malware detection framework for windows based on API calls and deep learning techniques](https://linkinghub.elsevier.com/retrieve/pii/S1084804523001236) (September 2023)  :star:
* :mortar\_board: [An application of machine learning to analysis of packed mac malware](https://scholar.dsu.edu/theses/381) (May 2022)
* :notebook: [Application of string kernel based support vector machine for malware packer identification](https://ieeexplore.ieee.org/document/6707043) (August 2013)
* :newspaper: [The application research of virtual machine in packers](https://www.semanticscholar.org/paper/The-Application-Research-of-Virtual-Machine-in-Wen-yu/fff04e0073ac2018bff5242919cdca47deacad7a) (August 2011)
* :notebook: [AppSpear: Bytecode decrypting and DEX reassembling for packed Android malware](https://link.springer.com/chapter/10.1007/978-3-319-26362-5_17) (November 2015)
* :newspaper: [The arms race: Adversarial search defeats entropy used to detect malware](https://www.sciencedirect.com/science/article/pii/S0957417418306535) (October 2018)
* :closed\_book: [Assessing static and dynamic features for packing detection](https://link.springer.com/chapter/10.1007/978-3-031-73887-6_12) (October 2024)  :star:
* :page\_facing\_up: [Assessing the impact of packing on machine learning-based malware detection and classification systems](https://www.sciencedirect.com/science/article/pii/S016740482500183X) (September 2025)  :star: :star:
* :newspaper: [Auditing static machine learning anti-Malware tools against metamorphic attacks](https://linkinghub.elsevier.com/retrieve/pii/S0167404820304326) (March 2021)
* :mortar\_board: [Automated static analysis of virtual-machine packers](https://core.ac.uk/outputs/16750878) (August 2013)
* :newspaper: [Automatic analysis of malware behavior using machine learning](https://dl.acm.org/doi/10.5555/2011216.2011217) (December 2011)
* :newspaper: [Automatic generation of adversarial examples for interpreting malware classifiers](https://www.semanticscholar.org/reader/040a0020e054e050e52a829902cfe0defad8c6ac) (March 2020)
* :notebook: [Automatic static unpacking of malware binaries](https://ieeexplore.ieee.org/document/5328814) (October 2009)
* :newspaper: [BareUnpack: Generic unpacking on the bare-metal operating system](https://www.jstage.jst.go.jp/article/transinf/E101.D/12/E101.D_2017EDP7424/_article) (December 2018)
* :newspaper: [Benchmark for filter methods for feature selection in high-dimensional classification data](https://linkinghub.elsevier.com/retrieve/pii/S016794731930194X) (March 2020)
* :newspaper: [Beyond the sandbox: Leveraging symbolic execution for evasive malware classification](https://linkinghub.elsevier.com/retrieve/pii/S016740482400498X) (February 2025)  :star:
* :notebook: [Beyond the wrapper: Identifying artifact reliance in static malware classifiers using TRUSTEE](https://doi.org/10.1109/CARS70730.2026.11826915) (October 2026)  :star:
* :newspaper: [Binary-code obfuscations in prevalent packer tools](https://dl.acm.org/doi/10.1145/2522968.2522972) (October 2013)
* :newspaper: [BinStat tool for recognition of packed executables](http://www.ijofcs.org/abstract-v06n1-pp03.html) (September 2010)
* :newspaper: [Birds of a feature: Intrafamily clustering for version identification of packed malware](https://ieeexplore.ieee.org/document/8951062) (September 2020)
* :notebook: [BitBlaze: A new approach to computer security via binary analysis](https://link.springer.com/chapter/10.1007/978-3-540-89862-7_1) (December 2008)
* :notebook: [BODMAS: An open dataset for learning based temporal analysis of PE malware](https://ieeexplore.ieee.org/document/9474321) (May 2021)  :star:
* :notebook: [Boosting scalability in anomaly-based packed executable filtering](https://link.springer.com/chapter/10.1007%2F978-3-642-34704-7_3) (November 2011)
* :newspaper: [BPFDex: Enabling robust Android apps unpacking via Android Kernel](https://doi.org/10.1109/TIFS.2025.3594559) (July 2025)  :star:
* :mortar\_board: [Building a malware mutation tool](https://dial.uclouvain.be/memoire/ucl/object/thesis:45960) (June 2024)  :star:
* :mortar\_board: [Building a smart and automated tool for packed malware detection using machine learning](https://dial.uclouvain.be/memoire/ucl/en/object/thesis:25193) (June 2020)
* :mortar\_board: [Building high-quality datasets of packed executables - Enhancing static detection models via curated packed binary datasets](https://hdl.handle.net/2078.2/44553) (August 2025)  :star:
* :newspaper: [Bypassing anti-analysis of commercial protector methods using DBI tools](https://ieeexplore.ieee.org/document/9312198) (January 2021)  :star:
* :newspaper: [Bypassing heaven’s gate technique using black-box testing](https://www.mdpi.com/1424-8220/23/23/9417) (November 2023)  :star:
* :notebook: [BYTEWEIGHT: Learning to recognize functions in binary code](https://www.usenix.org/conference/usenixsecurity14/technical-sessions/presentation/bao) (August 2014)
* :notebook: [ByteWise: A case study in neural network obfuscation identification](https://ieeexplore.ieee.org/document/8301720/) (January 2018)
* :notebook: [CAP - A context-aware framework for detection and analysis of packed malware](https://doi.org/10.1109/FIT63703.2024.10838408) (December 2024)  :star:
* :notebook: [Certified robustness of static deep learning-based malware detectors against patch and append attacks](https://dl.acm.org/doi/10.1145/3605764.3623914) (November 2023)  :star:
* :notebook: [Challenging anti-virus through evolutionary malware obfuscation](https://link.springer.com/chapter/10.1007%2F978-3-319-31153-1_11) (April 2016)
* :notebook: [Chosen-instruction attack against commercial code virtualization obfuscators](https://ink.library.smu.edu.sg/sis_research/7354) (April 2022)  :star:
* :notebook: [Classification model of packed malware with attention mechanism](https://doi.org/10.1117/12.2683184) (June 2023)
* :newspaper: [Classification of malware by using structural entropy on convolutional neural networks](https://ojs.aaai.org/index.php/AAAI/article/view/11409) (April 2018)
* :newspaper: [Classification of packed executables for accurate computer virus detection](http://www.sciencedirect.com/science/article/pii/S0167865508002110) (October 2008)
* :notebook: [Classifying packed malware represented as control flow graphs using deep graph convolutional neural network](https://ieeexplore.ieee.org/document/9103752) (March 2020)
* :notebook: [Classifying packed programs as malicious software detected](https://www.semanticscholar.org/paper/Classifying-Packed-Programs-as-Malicious-Software-Osaghae/676f38819a0ed3028acce36f4f11b0c77e4cc0ae) (December 2016)
* :newspaper: [A close look at a daily dataset of malware samples](https://dl.acm.org/doi/10.1145/3291061) (January 2019)  :star:
* :mortar\_board: [Code obfuscation techniques for software protection](https://cosicdatabase.esat.kuleuven.be/backend/publications/files/these/199) (April 2012)
* :notebook: [Collective classification for packed executable identification](https://dl.acm.org/doi/proceedings/10.1145/2030376) (September 2011)
* :newspaper: [A compact multi-step framework for packing identification in portable executable files for malware analysis](https://www.researchsquare.com/article/rs-3974855/v1) (February 2024)  :star:
* :notebook: [A comparative analysis of classifiers in the recognition of packed executables](https://ieeexplore.ieee.org/abstract/document/8995252) (November 2019)
* :newspaper: [A comparative analysis of software protection schemes](https://www.researchgate.net/publication/281653855_A_Comparative_Analysis_of_Software_Protection_Schemes) (June 2014)
* :notebook: [A comparative analysis of static and dynamic evasion techniques in packers for security product evaluation](https://doi.org/10.1109/ICoDSE68111.2025.11351851) (October 2025)  :star:
* :notebook: [A comparative assessment of malware classification using binary texture analysis and dynamic analysis](https://dl.acm.org/doi/10.1145/2046684.2046689) (September 2011)
* :notebook: [Comparing malware samples for unpacking: A feasibility study](https://ieeexplore.ieee.org/document/7782073) (August 2016)
* :newspaper: [A comparison of static, dynamic, and hybrid analysis for malware detection](https://link.springer.com/article/10.1007/s11416-015-0261-z) (February 2017)
* :mortar\_board: [Complexity-based packed executable classification with high accuracy](https://caislab.kaist.ac.kr/publication/thesis_files/2009/Thesis_Hanyoung.pdf) (December 2008)
* :notebook: [A comprehensive solution for obfuscation detection and removal based on comparative analysis of deobfuscation tools](https://ieeexplore.ieee.org/document/9645824) (October 2021)
* :mortar\_board: Computational-intelligence techniques for malware generation (October 2015)
* :newspaper: [Conceptual and empirical comparison of dimensionality reduction algorithms (PCA, KPCA, LDA, MDS, SVD, LLE, ISOMAP, LE, ICA, t-SNE)](https://linkinghub.elsevier.com/retrieve/pii/S1574013721000186) (May 2021)
* :newspaper: [A consistently-executing graph-based approach for malware packer identification](https://ieeexplore.ieee.org/document/8695825) (April 2019)  :star:
* :newspaper: [Construction and evaluation of the new heuristic malware detection mechanism based on executable files static analysis](http://link.springer.com/10.1007/s11416-017-0309-3) (August 2018)
* :notebook: [A control flow graph-based signature for packer identification](https://ieeexplore.ieee.org/document/8170793) (October 2017)
* :newspaper: [Control flow-based opcode behavior analysis for malware detection](https://www.sciencedirect.com/science/article/pii/S0167404814000558) (July 2014)
* :bookmark: [A core-structure-based automated analysis tool for commercial virtualization obfuscation deobfuscation](https://arxiv.org/abs/2605.30902) (May 2026)  :star:
* :notebook: [Countering entropy measure attacks on packed software detection](https://ieeexplore.ieee.org/document/6181079) (January 2012)
* :notebook: [Cryptographic function detection in obfuscated binaries via bit-precise symbolic loop mapping](https://ieeexplore.ieee.org/abstract/document/7958617) (May 2017)
* :bookmark: [Deceiving end-to-end deep learning malware detectors using adversarial examples](https://arxiv.org/abs/1802.04528) (January 2019)  :star:
* :notebook: [Deceiving portable executable malware classifiers into targeted misclassification with practical adversarial examples](https://dl.acm.org/doi/10.1145/3374664.3375741) (March 2020)
* :page\_facing\_up: [Decoding the secrets of machine learning in malware classification: A deep dive into datasets, feature extraction, and model performance](https://dl.acm.org/doi/10.1145/3576915.3616589) (November 2023)  :star:
* :newspaper: [Deep learning for cybersecurity classification: Utilizing depth-wise CNN and attention mechanism on VM-Obfuscated data](https://doi.org/10.3390/electronics13173393) (August 2024)  :star:
* :newspaper: [DeepVMUnProtect: Neural network-based recovery of VM-Protected Android Apps for semantics-aware malware detection](https://doi.org/10.1109/TIFS.2025.3550049) (March 2025)  :star:
* :notebook: [Democratizing generic malware unpacking](https://doi.org/10.1109/EuroSPW67616.2025.00010) (June 2025)  :star:
* :notebook: [Denial-of-service attacks on host-based generic unpackers](https://link.springer.com/chapter/10.1007/978-3-642-11145-7_19) (December 2009)
* :mortar\_board: [Deobfuscation of packed and virtualization-obfuscation protected binaries](https://repository.arizona.edu/handle/10150/202716) (June 2011)
* :closed\_book: [Deobfuscation of virtualization-obfuscated code through symbolic execution and compilation optimization](https://link.springer.com/10.1007/978-3-319-89500-0_28) (April 2018)
* :notebook: [Deobfuscation of virtualization-obfuscated software: A semantics-based approach](https://dl.acm.org/doi/10.1145/2046707.2046739) (October 2011)
* :notebook: [Design and development of a new scanning core engine for malware detection](https://ieeexplore.ieee.org/document/6388212) (October 2012)
* :mortar\_board: [Design and implementation of a modular executable packer - Experimenting with packing techniques and static detection](https://hdl.handle.net/2078.2/42846) (June 2025)  :star:
* :notebook: [Design and performance evaluation of binary code packing for protecting embedded software against reverse engineering](https://ieeexplore.ieee.org/document/5479571) (May 2010)
* :newspaper: [Detecting obfuscated malware using reduced opcode set and optimised runtime trace](https://security-informatics.springeropen.com/articles/10.1186/s13388-016-0027-2) (May 2016)
* :notebook: [Detecting obfuscated viruses using cosine similarity analysis](https://ieeexplore.ieee.org/document/4148653/) (March 2007)
* :notebook: [Detecting packed executable file: Supervised or anomaly detection method?](https://ieeexplore.ieee.org/abstract/document/7784628) (August 2016)
* :newspaper: [Detecting packed executables based on raw binary data](https://www.semanticscholar.org/paper/DETECTING-PACKED-EXECUTABLES-BASED-ON-RAW-BINARY-Nataraja-Jacobb/53371424fb79de29a096e563b07fcae432f4d201) (June 2010)
* :notebook: [Detecting packed executables using steganalysis](https://ieeexplore.ieee.org/document/7018361) (December 2014)
* :mortar\_board: [Detecting packed PE files: Executable file analysis for the Windows operating system](https://uia.brage.unit.no/uia-xmlui/handle/11250/2823655) (June 2021)  :star:
* :notebook: [Detecting traditional packers, decisively](https://link.springer.com/chapter/10.1007/978-3-642-41284-4_10) (October 2013)
* :newspaper: [Detecting unknown malicious code by applying classification techniques on opcode patterns](https://doi.org/10.1186/2190-8532-1-1) (February 2012)
* :notebook: [Detection of metamorphic malware packers using multilayered LSTM networks](https://link.springer.com/10.1007/978-3-030-61078-4_3) (November 2020)  :star:
* :notebook: [Detection of packed executables using support vector machines](https://ieeexplore.ieee.org/document/6016774) (July 2011)
* :notebook: [Detection of packed malware](https://dl.acm.org/doi/10.1145/2490428.2490431) (August 2012)
* :newspaper: [Development of integrated unpacking and deobfuscation automation system for static analysis](https://doi.org/10.53051/ksfs.2023.24.2.5) (November 2023)
* :notebook: [Devmp: A virtual instruction extraction method for commercial code virtualization obfuscators](https://doi.org/10.1145/3755881.3755892) (June 2025)  :star:
* :notebook: [DexHunter: Toward extracting hidden code from packed Android applications](https://link.springer.com/chapter/10.1007/978-3-319-24177-7_15) (September 2015)  :star:
* :notebook: [Disabling anti-debugging techniques for unpacking system in user-level debugger](https://ieeexplore.ieee.org/document/8939719) (October 2019)
* :newspaper: [Do denoising autoencoders improve image-based static malware detection under synthetic byte-level obfuscation and UPX packing? A controlled evaluation](https://doi.org/10.3390/electronics15225237) (November 2026)  :star:
* :newspaper: [DroidPDF: The obfuscation resilient packer detection framework for Android Apps](https://ieeexplore.ieee.org/document/9144572) (July 2020)  :star:
* :newspaper: [DTDroid: Adversarial packed Android malware detection based on traffic and dynamic behavioral](https://doi.org/10.1109/JIOT.2024.3477442) (February 2025)  :star:
* :notebook: [Dynamic binary instrumentation for deobfuscation and unpacking](https://hal.inria.fr/inria-00431666) (November 2009)
* :notebook: [Dynamic classification of packing algorithms for inspecting executables using entropy analysis](https://ieeexplore.ieee.org/document/6703681) (October 2013)
* :notebook: [A dynamic heuristic method for detecting packed malware using naive bayes](https://ieeexplore.ieee.org/document/8959765) (November 2019)
* :newspaper: [Effective, efficient, and robust packing detection and classification](http://www.sciencedirect.com/science/article/pii/S0167404818311040) (May 2019)  :star: :star:
* :newspaper: [An efficient algorithm to extract control flow-based features for ioT malware detection](https://academic.oup.com/comjnl/article-abstract/64/4/599/5940626) (April 2021)
* :notebook: [Efficient and automatic instrumentation for packed binaries](https://link.springer.com/chapter/10.1007/978-3-642-02617-1_32) (June 2009)
* :newspaper: [Efficient automatic original entry point detection](https://www.airitilibrary.com/Article/Detail/10162364-201907-201906210002-201906210002-887-902) (January 2019)
* :newspaper: [An efficient block-discriminant identification of packed malware](https://link.springer.com/article/10.1007%2Fs12046-015-0399-x) (August 2015)
* :notebook: [Efficient malware packer identification using support vector machines with spectrum kernel](https://ieeexplore.ieee.org/document/6621654) (July 2013)
* :newspaper: [Efficient SVM based packer identification with binary diffing measures](https://ieeexplore.ieee.org/document/8754440) (July 2019)
* :newspaper: [ELF-Miner: Using structural knowledge and data mining methods to detect new (Linux) malicious executables](https://dl.acm.org/doi/10.5555/2150963.2150968) (March 2012)
* :notebook: [EMBER2024 - A benchmark dataset for holistic evaluation of malware classifiers](https://dl.acm.org/doi/10.1145/3711896.3737431) (August 2025)  :star:
* :bookmark: [EMBER: An open dataset for training static PE malware machine learning models](https://arxiv.org/abs/1804.04637) (April 2018)  :star: :star:
* :notebook: [An empirical evaluation of an unpacking method implemented with dynamic binary instrumentation](https://www.jstage.jst.go.jp/article/transinf/E94.D/9/E94.D_9_1778/_article) (September 2011)
* :notebook: [Encoded executable file detection technique via executable file header analysis](https://www.earticle.net/Article/A105986) (April 2009)
* :newspaper: [An end-to-end packing detection method based on autoencoder features](https://doi.org/10.1186/s42400-025-00508-9) (June 2026)  :star:
* :newspaper: [Enhanced metamorphic techniques-A case study against havex malware](https://ieeexplore.ieee.org/document/9504559/) (August 2021)
* :notebook: [Enhancing machine learning based malware detection model by reinforcement learning](https://dl.acm.org/doi/10.1145/3290480.3290494) (November 2018)
* :notebook: [Entropy analysis to classify unknown packing algorithms for malware detection](https://link.springer.com/article/10.1007/s10207-016-0330-4) (May 2016)
* :newspaper: [An entropy-based distance measure for analyzing and detecting metamorphic malware](http://link.springer.com/10.1007/s10489-017-1045-6) (June 2018)
* :notebook: [Entropy-driven visualization in gview: Unveiling the unknown in binary file formats](https://ieeexplore.ieee.org/document/10896404) (September 2024)  :star:
* :newspaper: [ERMDS: A obfuscation dataset for evaluating robustness of learning-based malware detection system](https://www.scopus.com/inward/record.uri?eid=2-s2.0-85172316495\&doi=10.1016%2fj.tbench.2023.100106\&partnerID=40\&md5=74252d50feb21959b6563650c1c977c2) (May 2023)
* :notebook: [ESCAPE: Entropy score analysis of packed executable](https://dl.acm.org/doi/10.1145/2388576.2388607) (October 2012)
* :notebook: [Ether: Malware analysis via hardware virtualization extensions](https://dl.acm.org/doi/10.1145/1455770.1455779) (October 2008)
* :notebook: [Eureka: A framework for enabling static malware analysis](https://link.springer.com/chapter/10.1007%2F978-3-540-88313-5_31) (October 2008)
* :newspaper: [Evading anti-malware engines with deep reinforcement learning](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=\&arnumber=8676031) (March 2019)
* :notebook: [Evading packing detection: Breaking heuristic-based static detectors](https://link.springer.com/chapter/10.1007/978-3-031-64171-8_9) (July 2024)  :star:
* :notebook: [Experimental comparison of machine learning models in malware packing detection](https://ieeexplore.ieee.org/document/9237007) (September 2020)
* :notebook: [An experimental evaluation on proposing a methodology for assessment of packing in DFIR of ransomware binaries](https://doi.org/10.34190/iccws.20.1.3265) (March 2025)  :star:
* :notebook: [An experimental study on identifying obfuscation techniques in packer](https://docplayer.net/63501103-An-experimental-study-on-identifying-obfuscation-techniques-in-packer.html) (June 2016)
* :notebook: [Experimental toolkit for manipulating executable packing](https://link.springer.com/chapter/10.1007/978-3-031-61231-2_17) (June 2024)  :star:
* :mortar\_board: [Experimental toolkit for studying executable packing - Analysis of the state-of-the-art packing detection techniques](https://dial.uclouvain.be/memoire/ucl/en/object/thesis%3A35692) (June 2022)
* :notebook: [Exploring adversarial examples in malware detection](https://ieeexplore.ieee.org/document/8844597) (May 2019)  :star:
* :newspaper: [Fast and robust fixed-point algorithms for independent component analysis](https://ieeexplore.ieee.org/document/761722) (May 1999)
* :notebook: [A fast flowgraph based classification system for packed and polymorphic malware on the endhost](https://ieeexplore.ieee.org/document/5474800/) (April 2010)
* :notebook: [A fast randomness test that preserves local detail](https://researchrepository.rmit.edu.au/esploro/outputs/conferenceProceeding/A-fast-randomness-test-that-preserves-local-detail/9921861589001341) (October 2008)
* :newspaper: [Feature selection for malware detection based on reinforcement learning](https://ieeexplore.ieee.org/document/8920059) (December 2019)
* :newspaper: [Feature selection for packer classification based on association rule mining](https://www.sciencedirect.com/science/article/pii/S0952197624012417) (August 2024)  :star:
* :notebook: [Feature set reduction for the detection of packed executables](https://ieeexplore.ieee.org/document/6912767) (June 2014)
* :newspaper: [File packing from the malware perspective: Techniques, analysis approaches, and directions for enhancements](https://dl.acm.org/doi/10.1145/3530810) (December 2022)  :star:
* :notebook: [Fileprints: Identifying file types by n-gram analysis](https://ieeexplore.ieee.org/document/1495935) (June 2005)
* :notebook: [A fine-grained classification approach for the packed malicious code](https://link.springer.com/chapter/10.1007/978-3-642-34129-8_49) (October 2012)
* :notebook: [Forced execution for malware protected by commercial virtualization obfuscators](https://doi.org/10.1145/3830454.3832741) (November 2026)  :star:
* :newspaper: [A framework for metamorphic malware analysis and real-time detection](https://linkinghub.elsevier.com/retrieve/pii/S0167404814001576) (February 2015)
* :newspaper: [Functionality-preserving black-box optimization of adversarial windows malware](https://ieeexplore.ieee.org/document/9437194) (May 2021)  :star:
* :newspaper: [G3MD: Mining frequent opcode sub-graphs for metamorphic malware detection of existing families](https://linkinghub.elsevier.com/retrieve/pii/S0957417418303580) (December 2018)
* :bookmark: [Generating adversarial malware examples for black-box attacks based on GAN](http://arxiv.org/abs/1702.05983) (February 2020)  :star:
* :notebook: [A generic approach to automatic deobfuscation of executable code](https://ieeexplore.ieee.org/document/7163054) (May 2015)  :star:
* :notebook: [Generic black-box end-to-end attack against state of the art API call based malware classifiers](https://link.springer.com/chapter/10.1007/978-3-030-00470-5_23) (September 2018)
* :mortar\_board: [Generic malware unpacking: Existing solutions, requirements, new approach for Windows Malware](https://hdl.handle.net/20.500.11811/13547) (October 2025)  :star:
* :newspaper: [Generic packing detection using several complexity analysis for accurate malware detection](https://www.researchgate.net/publication/332594129_Generic_Packing_Detection_using_Several_Complexity_Analysis_for_Accurate_Malware_Detection?channel=doi\&linkId=5cbf828b299bf120977ac78a\&showFulltext=true) (January 2014)
* :notebook: [Generic unpacker of executable files](https://www.semanticscholar.org/paper/Generic-Unpacker-of-Executable-Files-Milkovi/413321c5a473d59c18e861c1478cd44f88142275) (April 2015)
* :notebook: [Generic unpacking method based on detecting original entry point](https://link.springer.com/chapter/10.1007/978-3-642-42054-2_74) (November 2013)
* :bookmark: [Generic unpacking of self-modifying, aggressive, packed binary programs](https://arxiv.org/abs/0905.4581) (May 2009)
* :notebook: [Generic unpacking techniques](https://ieeexplore.ieee.org/document/4909168) (February 2009)
* :notebook: [Generic unpacking using entropy analysis](https://ieeexplore.ieee.org/document/5665789) (October 2010)
* :notebook: [GUARD: Generic API de-obfuscation and obfuscated malware unpacking with sIAT](https://dl.acm.org/doi/10.1145/3672608.3707893) (March 2025)  :star:
* :newspaper: [Gupacker: Generalized unpacking framework for Android Malware](https://doi.org/10.1109/TIFS.2025.3558592) (April 2025)  :star:
* :newspaper: [Hashing-based encryption and anti-debugger support for packing multiple files into single executable](http://ijarcs.info/index.php/Ijarcs/article/view/5526/4622) (February 2018)
* :notebook: [A heuristic approach for detection of obfuscated malware](https://ieeexplore.ieee.org/document/5137328) (June 2009)
* :newspaper: [A heuristics-based static analysis approach for detecting packed PE binaries](http://article.nadiapub.com/IJSIA/vol7_no5/24.pdf) (October 2013)
* :notebook: [Hide my payload: An empirical study of antimalware evasion tools](https://doi.org/10.1109/BigData59044.2023.10386838) (December 2023)
* :notebook: [Highlighting the impact of packed executable alterations with unsupervised learning](https://link.springer.com/chapter/10.1007/978-3-031-89350-6_23) (April 2025)  :star:
* :newspaper: [Hunting for metamorphic engines](http://link.springer.com/10.1007/s11416-006-0028-7) (November 2006)
* :newspaper: [Identifying malware packers through multilayer feature engineering in static analysis](https://www.mdpi.com/2078-2489/15/2/102) (February 2024)  :star: :star:
* :notebook: [An implementation of a generic unpacking method on Bochs Emulator](https://www.semanticscholar.org/paper/An-Implementation-of-a-Generic-Unpacking-Method-on-HyungChanKim-Daisuke/d5c947520815105231673f1b87af57ed6abd379c) (September 2009)
* :newspaper: [An improved method for packed malware detection using PE header and section table information](https://www.mecs-press.org/ijcnis/ijcnis-v11-n9/v11n9-2.html) (September 2019)
* :newspaper: [Improving malware detection using multi-view ensemble learning](https://onlinelibrary.wiley.com/doi/abs/10.1002/sec.1600) (August 2016)
* :scroll: [Incremental clustering of malware packers using features based on transformed CFG](https://hal.science/hal-03940881) (November 2022)
* :notebook: [Information theoretic method for classification of packed and encoded files](https://dl.acm.org/doi/10.1145/2799979.2800015) (September 2015)
* :notebook: [Inspecting virtual machine diversification inside virtualization obfuscation](https://doi.org/10.1109/SP61157.2025.00071) (May 2025)  :star:
* :notebook: [Instructions-based detection of sophisticated obfuscation and packing](https://ieeexplore.ieee.org/document/6956729) (October 2014)
* :bookmark: [Intriguing properties of adversarial ML attacks in the problem space](https://arxiv.org/abs/1911.02142) (March 2020)  :star:
* :bookmark: [Intriguing properties of neural networks](https://arxiv.org/abs/1312.6199) (February 2014)  :star:
* :newspaper: [A learning model to detect maliciousness of portable executable using integrated feature set](https://www.sciencedirect.com/science/article/pii/S1319157817300149) (January 2017)
* :bookmark: [Learning to evade static PE machine learning malware models via reinforcement learning](https://arxiv.org/abs/1801.08917) (January 2018)  :star:
* :notebook: [Leveraging hardware performance counters for efficient classification of binary packers](https://doi.org/10.1109/TrustCom60117.2023.00252) (November 2023)
* :notebook: [Limits of static analysis for malware detection](https://ieeexplore.ieee.org/document/4413008) (December 2007)
* :green\_book: [Longitudinal study of the prevalence of malware evasive techniques](https://arxiv.org/abs/2112.11289) (December 2021)
* :notebook: [Low-entropy packed binary detection via accurate hardware events profiling](https://doi.org/10.1109/HOST64725.2025.11050036) (May 2025)  :star:
* :bookmark: [MAB-Malware: A reinforcement learning framework for attacking static malware classifiers](https://arxiv.org/abs/2003.03100) (April 2021)  :star:
* :newspaper: [Machine and deep learning for packing-based polymorphic malware detection: A KDD-based statistical and risk framework](https://doi.org/10.3389/frai.2026.1978488) (December 2026)  :star:
* :notebook: [A machine-learning-based framework for supporting malware detection and analysis](https://link.springer.com/chapter/10.1007/978-3-030-86970-0_25) (September 2021)
* :mortar\_board: [Maitland: Analysis of packed and encrypted malware via paravirtualization extensions](https://dspace.library.uvic.ca/handle/1828/3866) (June 2012)
* :notebook: [Mal-EVE: Static detection model for evasive malware](https://ieeexplore.ieee.org/document/7497952) (August 2015)
* :newspaper: [Mal-flux: Rendering hidden code of packed binary executable](http://www.sciencedirect.com/science/article/pii/S1742287618303736) (March 2019)
* :newspaper: [Mal-XT: Higher accuracy hidden-code extraction of packed binary executable](https://iopscience.iop.org/article/10.1088/1757-899X/453/1/012001) (November 2018)
* :newspaper: [Mal-xtract: Hidden code extraction using memory analysis](https://iopscience.iop.org/article/10.1088/1742-6596/801/1/012058) (January 2017)
* :newspaper: [MaliCage: A packed malware family classification framework based on DNN and GAN](https://www.sciencedirect.com/science/article/pii/S2214212622001296) (August 2022)  :star:
* :newspaper: [The MALICIA dataset: Identification and analysis of drive-by download operations](https://dl.acm.org/doi/abs/10.1007/s10207-014-0248-7) (February 2015)
* :newspaper: [Malware analysis using multiple API sequence mining control flow graph](https://arxiv.org/abs/1707.02691) (July 2017)
* :newspaper: [Malware analysis using visualized images and entropy graphs](https://link.springer.com/article/10.1007%2Fs10207-014-0242-0) (February 2015)
* :mortar\_board: [Malware detection through opcode sequence analysis using machine learning](https://api.semanticscholar.org/CorpusID:70282638) (June 2015)
* :notebook: [Malware family classification method based on static feature extraction](https://ieeexplore.ieee.org/document/8322598) (December 2017)
* :notebook: [Malware images: Visualization and automatic classification](https://dl.acm.org/doi/10.1145/2016904.2016908) (July 2011)
* :notebook: [Malware makeover: Breaking ML-based static analysis by modifying executable bytes](http://arxiv.org/abs/1912.09064) (May 2021)  :star:
* :notebook: [Malware obfuscation techniques: A brief survey](https://ieeexplore.ieee.org/document/5633410) (November 2010)
* :notebook: [Malware obfuscation through evolutionary packers](https://dl.acm.org/doi/10.1145/2739482.2764940) (July 2015)
* :newspaper: [Malwise - An effective and efficient classification system for packed and polymorphic malware](https://ieeexplore.ieee.org/document/6171162) (June 2013)
* :notebook: [McBoost: Boosting scalability in malware collection and analysis using statistical classification of executables](https://ieeexplore.ieee.org/document/4721567) (December 2008)
* :closed\_book: [Measuring and defeating anti-instrumentation-equipped malware](http://link.springer.com/10.1007/978-3-319-60876-1_4) (June 2017)  :star:
* :notebook: [Memory behavior-based automatic malware unpacking in stealth debugging environment](https://ieeexplore.ieee.org/document/5665794) (October 2010)
* :notebook: [MetaAware: Identifying metamorphic malware](https://ieeexplore.ieee.org/document/4413007) (December 2007)
* :notebook: [Metadata recovery from obfuscated programs using machine learning](https://dl.acm.org/doi/10.1145/3015135.3015136) (December 2016)
* :newspaper: [Metamorphic malware detection based on support vector machine classification of malware sub-signatures](http://telkomnika.uad.ac.id/index.php/TELKOMNIKA/article/view/3850) (September 2016)
* :newspaper: [Metamorphic malware identification using engine-specific patterns based on co-opcode graphs](https://linkinghub.elsevier.com/retrieve/pii/S0920548919302685) (August 2020)
* :notebook: [A method for packed (and unpacked) malware detection by means of convolutional neural networks](https://doi.org/10.5220/0013210400003979) (June 2025)  :star:
* :newspaper: [Mimicking anti-viruses with machine learning and entropy profiles](https://www.mdpi.com/1099-4300/21/5/513) (May 2019)
* :notebook: [MLxPack: Investigating the effects of packers on ML-based malware detection systems using static and dynamic traits](https://dl.acm.org/doi/10.1145/3494108.3522768) (May 2022)  :star:
* :notebook: [Modern Linux malware exposed](https://www.eurecom.fr/fr/publication/5584) (June 2018)
* :newspaper: [MSG: Missing-sequence generator for metamorphic malware detection](https://www.sciencedirect.com/science/article/pii/S2214212624002643) (March 2025)  :star:
* :bookmark: [A multi-task mixture of experts framework for malware classification, packing detection, and family attribution](https://arxiv.org/abs/2606.30572) (June 2026)  :star:
* :notebook: [MutantX-S: Scalable malware clustering based on static features](https://www.usenix.org/conference/atc13/technical-sessions/presentation/hu) (June 2013)
* :notebook: [Navigating concept drift and packing complexity in malware family classification](https://ceur-ws.org/Vol-3920/paper07.pdf) (October 2024)  :star:
* :notebook: [The new signature generation method based on an unpacking algorithm and procedure for a packer detection](https://www.earticle.net/Article/A147420) (February 2011)
* :bookmark: [Novel feature extraction, selection and fusion for effective malware family classification](https://arxiv.org/abs/1511.04317) (March 2016)
* :newspaper: [A novel framework for image-based malware detection with a deep neural network](https://linkinghub.elsevier.com/retrieve/pii/S0167404821002248) (October 2021)
* :notebook: [Obfuscation-resilient executable payload extraction from packed malware](https://www.usenix.org/conference/usenixsecurity21/presentation/cheng-binlin) (August 2021)  :star:
* :newspaper: [Obfuscation: The hidden malware](https://ieeexplore.ieee.org/document/5975134) (August 2011)
* :notebook: [Obfuscation: Where are we in anti-DSE protections? (a first attempt)](https://dl.acm.org/doi/10.1145/3371307.3371309) (December 2019)
* :notebook: [Obfuscator-LLVM: Software protection for the masses](https://ieeexplore.ieee.org/document/7174804) (May 2015)
* :notebook: [OmniUnpack: Fast, generic, and safe unpacking of malware](https://ieeexplore.ieee.org/document/4413009) (December 2007)
* :newspaper: [On deceiving malware classification with section injection](https://arxiv.org/abs/2208.06092) (August 2022)
* :bookmark: [On evaluating adversarial robustness](https://arxiv.org/abs/1902.06705) (February 2019)
* :notebook: [On the (Im)possibility of obfuscating programs](https://link.springer.com/chapter/10.1007/3-540-44647-8_1) (August 2001)
* :newspaper: [On the (im)possibility of obfuscating programs (2)](https://dl.acm.org/doi/10.1145/2160158.2160159) (April 2012)
* :newspaper: [On the adoption of anomaly detection for packed executable filtering](https://www.sciencedirect.com/science/article/pii/S0167404814000522?via%3Dihub) (June 2014)
* :notebook: [On the feasibility of malware unpacking via hardware-assisted loop profiling](https://dl.acm.org/doi/10.5555/3620237.3620656) (August 2023)  :star:
* :newspaper: [Opcode sequences as representation of executables for data-mining-based unknown malware detection](https://linkinghub.elsevier.com/retrieve/pii/S0020025511004336) (May 2013)
* :newspaper: [Opcodes as predictor for malware](https://www.inderscienceonline.com/doi/abs/10.1504/IJESDF.2007.016865) (January 2008)
* :notebook: [OPEM: A static-dynamic approach for machine-learning-based malware detection](https://link.springer.com/chapter/10.1007/978-3-642-33018-6_28) (September 2012)
* :notebook: [Original entry point detection based on graph similarity](https://link.springer.com/chapter/10.1007/978-3-031-57537-2_22) (April 2024)  :star:
* :newspaper: [An original entry point detection method with candidate-sorting for more effective generic unpacking](https://www.jstage.jst.go.jp/article/transinf/E98.D/4/E98.D_2014EDP7268/_article) (January 2015)
* :notebook: [Packed and unpacked malware detection by means of explainable federated machine learning](https://doi.org/10.5220/0014567500004103) (July 2026)  :star:
* :notebook: [Packed code detection using shannon entropy and homomorphic encrypted executables](https://ieeexplore.ieee.org/document/10793050) (October 2024)  :star:
* :newspaper: [Packed malware detection using entropy related analysis: A survey](https://www.semanticscholar.org/paper/7bc891420300f6e4c4d97d19a14d5c6a4dd422f0) (November 2015)
* :bookmark: [Packed malware detection using grayscale binary-to-image representations](https://arxiv.org/abs/2512.15414) (December 2025)  :star:
* :newspaper: [Packed malware variants detection using deep belief networks](https://www.matec-conferences.org/articles/matecconf/abs/2020/05/matecconf_cscns2020_02002/matecconf_cscns2020_02002.html) (March 2020)
* :notebook: [Packed PE file detection for malware forensics](https://ieeexplore.ieee.org/document/5404211) (December 2009)
* :newspaper: [Packer classification based on association rule mining](https://www.sciencedirect.com/science/article/pii/S1568494622005245) (July 2022)  :star:
* :notebook: [Packer classifier based on PE header information](https://dl.acm.org/doi/10.1145/2746194.2746213) (April 2015)
* :newspaper: [Packer detection for multi-layer executables using entropy analysis](https://www.mdpi.com/1099-4300/19/3/125) (March 2017)
* :notebook: [Packer identification based on metadata signature](https://dl.acm.org/doi/10.1145/3151137.3160687) (December 2017)
* :notebook: [Packer identification method based on byte sequences](https://onlinelibrary.wiley.com/doi/abs/10.1002/cpe.5082) (November 2018)
* :newspaper: [A packer identification method based on section-entropy plot](https://link.springer.com/article/10.1186/s42400-025-00416-y) (February 2026)  :star:
* :notebook: [Packer identification method for multi-layer executables with k-Nearest neighbor of entropies](https://ieeexplore.ieee.org/document/9366089) (October 2020)
* :notebook: [Packer identification using byte plot and Markov plot](https://link.springer.com/article/10.1007/s11416-015-0249-8) (September 2015)
* :notebook: [Packer identification using grayscale images of binaries](https://doi.org/10.1109/CSR69374.2026.11759852) (August 2026)  :star:
* :notebook: [Packer identification using hidden Markov model](https://link.springer.com/chapter/10.1007/978-3-319-69456-6_8) (November 2017)
* :mortar\_board: [Packer-complexity analysis in PANDA](https://webthesis.biblio.polito.it/7519/) (January 2018)
* :notebook: [Packers and features: Efficacy of static analysis for packed Linux malware](https://doi.org/10.1109/ISDFS65363.2025.11012083) (April 2025)  :star:
* :notebook: [PackGenome: Automatically generating robust YARA rules for accurate malware packer detection](https://dl.acm.org/doi/10.1145/3576915.3616625) (November 2023)  :star:
* :bookmark: [PackHero: A scalable graph-based approach for efficient packer identification](https://re.public.polimi.it/handle/11311/1284225) (July 2025)  :star:
* :mortar\_board: [Packing detection and classification relying on machine learning to stop malware propagation](https://theses.hal.science/tel-03781104) (December 2021)
* :notebook: [Packing induced bias in deep learning malware classifiers: A systematic experimental study](https://ieeexplore.ieee.org/abstract/document/11395794) (February 2026)  :star:
* :notebook: [A packing-insensitive detection method for Android Malware based on image representation](https://doi.org/10.1109/APSEC66846.2025.00074) (December 2025)  :star:
* :mortar\_board: [Pandora's Bochs: Automatic unpacking of malware](https://www.researchgate.net/publication/268355151_Pandora%27s_Bochs_Automatic_Unpacking_of_Malware) (January 2008)
* :notebook: [Pattern recognition techniques for the classification of malware packers](https://link.springer.com/chapter/10.1007/978-3-642-14081-5_23) (July 2010)
* :newspaper: [PE file features in detection of packed executables](https://www.ijcte.org/show-42-485-1.html) (January 2012)
* :notebook: [PE file header analysis-based packed PE file detection technique (PHAD)](https://ieeexplore.ieee.org/document/4654055) (October 2008)
* :notebook: [PE-Miner: Mining structural information to detect malicious executables in realtime](https://link.springer.com/chapter/10.1007/978-3-642-04342-0_7) (September 2009)
* :notebook: [PE-Probe: Leveraging packer detection and structural information to detect malicious portable executables](https://www.semanticscholar.org/paper/PE-Probe%3A-Leveraging-Packer-Detection-and-to-Detect-Shafiq-Tabish/9811ec751f2b5bb41ee46c0ee2a3b6eccc39bb9a) (June 2009)
* :notebook: [PEAL - Packed executable analysis](https://link.springer.com/chapter/10.1007/978-3-642-29280-4_28) (January 2012)
* :newspaper: [Performance evaluation of filter-based feature selection techniques in classifying portable executable files](https://linkinghub.elsevier.com/retrieve/pii/S1877050917328107) (January 2018)
* :newspaper: [PEzoNG: Advanced packer for automated evasion on Windows](https://link.springer.com/article/10.1007/s11416-022-00417-2) (December 2022)  :star:
* :newspaper: [Pinicorn: Towards automated dynamic analysis for unpacking 32-Bit PE malware](https://doi.org/10.3390/electronics13112081) (May 2024)  :star:
* :newspaper: [Pitfalls in machine learning for computer security](https://dl.acm.org/doi/10.1145/3643456) (October 2024)  :star:
* :notebook: [PolyPack: An automated online packing service for optimal antivirus evasion](https://dl.acm.org/doi/10.5555/1855876.1855885) (August 2009)
* :notebook: [PolyUnpack: Automating the hidden-code extraction of unpack-executing malware](https://ieeexplore.ieee.org/document/4041175) (December 2006)
* :newspaper: [POS: A recognition method for packed software in opened-set scenario](https://doi.org/10.3390/electronics14224450) (November 2025)  :star:
* :newspaper: [Potent and stealthy control flow obfuscation by stack based self-modifying code](http://ieeexplore.ieee.org/document/6473885/) (April 2013)
* :newspaper: [Practical attacks on machine learning: A case study on adversarial windows malware](https://arxiv.org/abs/2207.05548) (September 2022)
* :notebook: [Preprocessing of binary executable files towards retargetable decompilation](https://www.fit.vut.cz/research/publication/10200) (July 2013)
* :notebook: [Prevalence and impact of low-entropy packing schemes in the malware ecosystem](https://www.ndss-symposium.org/wp-content/uploads/2020/02/24297.pdf) (February 2020)  :star:
* :notebook: [Program obfuscation by strong cryptography](https://ieeexplore.ieee.org/document/5438087) (February 2010)
* :notebook: [RAMBO: Run-Time packer analysis with multiple branch observation](https://link.springer.com/chapter/10.1007/978-3-319-40667-1_10) (July 2016)
* :mortar\_board: [REFORM: A framework for malware packer analysis using information theory and statistical methods](https://scispace.com/papers/reform-a-framework-for-malware-packer-analysis-using-2muwuyaeox) (April 2010)
* :notebook: [Renovo: A hidden code extractor for packed executables](https://dl.acm.org/doi/10.1145/1314389.1314399) (November 2007)
* :notebook: [RePEconstruct: Reconstructing binaries with self-modifying code and import address table destruction](https://ieeexplore.ieee.org/document/7888727) (October 2016)
* :notebook: [RePEF — A system for restoring packed executable file for malware analysis](https://ieeexplore.ieee.org/document/6016777) (July 2011)
* :newspaper: [Replacement attacks against VM-protected applications](https://dl.acm.org/doi/10.1145/2365864.2151051) (September 2012)
* :notebook: [Research and implementation of compression shell unpacking technology for PE file](https://ieeexplore.ieee.org/document/5231651) (May 2009)
* :newspaper: [Research and implementation of packing technology for PE files](https://www.semanticscholar.org/paper/Research-and-Implementation-of-Packing-Technology-Senlin/c973f26f2ac8c1861cc5d714f0d579135fa1491e) (January 2013)
* :notebook: [Research of software information hiding algorithm based on packing technology](https://link.springer.com/chapter/10.1007/978-981-15-8086-4_8) (September 2020)
* :newspaper: [Resurrecting anti-virtualization and anti-debugging: Unhooking your hooks](https://linkinghub.elsevier.com/retrieve/pii/S0167739X20330284) (March 2021)  :star:
* :newspaper: [Revealing packed malware](https://ieeexplore.ieee.org/document/4639028) (September 2008)
* :notebook: [Reverse engineering self-modifying code: Unpacker extraction](https://ieeexplore.ieee.org/document/5645447) (October 2010)
* :mortar\_board: [Robust static analysis of portable executable malware](https://repo.zenk-security.com/Virus-Infections-Detections-Preventions/Robust%20Static%20Analysis%20ofPortable%20ExecutableMalware.pdf) (December 2014)
* :notebook: [SATURN - Software deobfuscation framework based on LLVM](https://dl.acm.org/doi/10.1145/3338503.3357721) (November 2019)
* :newspaper: [SCORE: Source code optimization & reconstruction](https://ieeexplore.ieee.org/document/9139493) (July 2020)
* :notebook: [SE-PAC: A self-evolving packer classifier against rapid packers evolution](https://dl.acm.org/doi/10.1145/3422337.3447848) (April 2021)  :star:
* :newspaper: [Secure and advanced unpacking using computer emulation](https://link.springer.com/article/10.1007%2Fs11416-007-0046-0) (August 2007)
* :bookmark: [Semantic validation of packer identification tools: Characterization, repair, and downstream impact](https://arxiv.org/abs/2605.25923) (May 2026)  :star:
* :notebook: [Semi-supervised learning for packed executable detection](https://ieeexplore.ieee.org/document/6060027) (September 2011)
* :notebook: [Semi-supervised learning for unknown malware detection](https://link.springer.com/chapter/10.1007/978-3-642-19934-9_53) (April 2011)
* :newspaper: [Sensitive system calls based packed malware variants detection using principal component initialized multilayers neural networks](https://cybersecurity.springeropen.com/articles/10.1186/s42400-018-0010-y) (September 2018)
* :newspaper: [Sequential opcode embedding-based malware detection method](https://www.sciencedirect.com/science/article/pii/S0045790622000210) (March 2022)
* :newspaper: [Singular value decomposition and metamorphic detection](http://link.springer.com/10.1007/s11416-014-0220-0) (November 2015)
* :newspaper: [SMASH: A malware detection method based on multi-feature ensemble learning](https://ieeexplore.ieee.org/document/8792043/) (August 2019)
* :newspaper: [Software protection through anti-debugging](http://ieeexplore.ieee.org/document/4218560/) (May 2007)
* :notebook: [SoK: (state of) the art of war: Offensive techniques in binary analysis](https://ieeexplore.ieee.org/document/7546500) (May 2016)
* :notebook: [SoK: Automatic deobfuscation of virtualization-protected applications](https://dl.acm.org/doi/10.1145/3465481.3465772) (August 2021)  :star:
* :notebook: [SoK: Deep packer inspection: A longitudinal study of the complexity of run-time packers](https://ieeexplore.ieee.org/document/7163053) (May 2015)  :star:
* :mortar\_board: [Source-free binary mutation for offense and defense](https://api.semanticscholar.org/CorpusID:113759144) (December 2014)
* :notebook: [SPADE: Signature based packer detection](https://dl.acm.org/doi/10.1145/2490428.2490442) (August 2012)
* :notebook: [Staged LLM-Based original entry point identification using disassembled code](https://doi.org/10.1109/CANDAR68384.2025.00010) (November 2025)  :star:
* :notebook: [Static analysis method on portable executable files for REMNUX based malware identification](https://ieeexplore.ieee.org/document/8923331) (October 2019)
* :notebook: [Static analysis of executables to detect malicious patterns](https://dl.acm.org/doi/10.5555/1251353.1251365) (August 2003)
* :mortar\_board: Static features exploration for executable packing with unsupervised learning (June 2023)  :star:
* :newspaper: [Static malware detection & subterfuge: Quantifying the robustness of machine learning and current anti-virus](http://arxiv.org/abs/1806.04773) (June 2018)  :star:
* :notebook: [A static, packer-agnostic filter to detect similar malware samples](https://link.springer.com/chapter/10.1007/978-3-642-37300-8_6) (July 2012)
* :newspaper: [Structural analysis of binary executable headers for malware detection optimization](http://link.springer.com/10.1007/s11416-016-0274-2) (May 2017)
* :newspaper: [Structural entropy and metamorphic malware](http://link.springer.com/10.1007/s11416-013-0185-4) (November 2013)
* :notebook: [Structural feature based anomaly detection for packed executable identification](https://link.springer.com/chapter/10.1007%2F978-3-642-21323-6_29) (June 2011)
* :notebook: [The study of evasion of packed PE from static detection](https://ieeexplore.ieee.org/document/6280206) (June 2012)
* :notebook: [A study of the packer problem and its solutions](https://link.springer.com/chapter/10.1007/978-3-540-87403-4_6) (September 2008)
* :newspaper: [A survey on adversarial attacks for malware analysis](https://ieeexplore.ieee.org/document/10806701) (December 2024)  :star:
* :newspaper: [A survey on automated dynamic malware-analysis techniques and tools](https://doi.org/10.1145/2089125.2089126) (March 2008)
* :notebook: [A survey on machine learning-based detection and classification technology of malware](https://ieeexplore.ieee.org/document/9718826) (September 2021)
* :newspaper: [A survey on malware analysis techniques: Static, dynamic, hybrid and memory analysis](https://ijaseit.insightsociety.org/index.php/ijaseit/article/view/6827) (September 2018)
* :notebook: [Survey on malware evasion techniques: State of the art and challenges](https://ieeexplore.ieee.org/abstract/document/6174775) (February 2012)
* :newspaper: [A survey on run-time packers and mitigation techniques](https://link.springer.com/article/10.1007/s10207-023-00759-y) (November 2023)  :star:
* :notebook: [Symbolic deobfuscation: From virtualized code back to the original](https://link.springer.com/chapter/10.1007/978-3-319-93411-2_17) (July 2018)
* :notebook: [Symbolic execution of obfuscated code](https://dl.acm.org/doi/10.1145/2810103.2813663) (October 2015)
* :notebook: [Syntia: Synthesizing the semantics of obfuscated code](https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/blazytko) (August 2017)
* :newspaper: [A systematical and longitudinal study of evasive behaviors in windows malware](https://linkinghub.elsevier.com/retrieve/pii/S0167404821003746) (February 2022)  :star:
* :newspaper: [A taint analysis framework applied to Android applications in the packed state](https://doi.org/10.23919/JCC.2023.03.022) (March 2023)
* :bookmark: [Technical report on the cleverhans v2.1.0 adversarial examples library](https://arxiv.org/abs/1610.00768) (June 2018)
* :notebook: [Things you may not know about Android (Un) packers: A systematic study based on whole-system emulation.](https://www.ndss-symposium.org/wp-content/uploads/2018/02/ndss2018_04A-4_Duan_paper.pdf) (February 2018)  :star:
* :notebook: [Thwarting real-time dynamic unpacking](https://dl.acm.org/doi/10.1145/1972551.1972556) (January 2011)
* :bookmark: [To unpack or not to unpack: Living with packers to enable dynamic analysis of Android Apps](https://arxiv.org/abs/2509.16340) (September 2025)  :star:
* :notebook: [A token strengthened encryption packer to prevent reverse engineering PE files](https://ieeexplore.ieee.org/document/7280213) (January 2015)
* :notebook: [Toward generic unpacking techniques for malware analysis with quantification of code revelation](https://www.researchgate.net/publication/255608911_Toward_Generic_Unpacking_Techniques_for_Malware_Analysis_with_Quantification_of_Code_Revelation) (August 2009)
* :notebook: [Towards generic malware unpacking: A comprehensive study on the unpacking behavior of malicious run-time packers](https://doi.org/10.1007/978-3-031-47748-5_14) (November 2023)  :star:
* :notebook: [Towards paving the way for large-scale Windows malware analysis: Generic binary unpacking with orders-of-magnitude performance boost](https://dl.acm.org/doi/10.1145/3243734.3243771) (October 2018)  :star:
* :notebook: [Towards static analysis of virtualization-obfuscated binaries](https://ieeexplore.ieee.org/document/6385102) (October 2012)
* :bookmark: [Transcending transcend: Revisiting malware classification in the presence of concept drift](https://arxiv.org/abs/2010.03856) (December 2021)  :star:
* :notebook: [Tutorial: An overview of malware detection and evasion techniques](https://inria.hal.science/hal-01964222) (December 2018)
* :newspaper: [Two techniques for detecting packed portable executable files](https://ieeexplore.ieee.org/document/6636333) (June 2013)
* :notebook: [Unconditional self-modifying code elimination with dynamic compiler optimizations](https://ieeexplore.ieee.org/document/5665795) (October 2010)
* :notebook: [Understanding Linux malware](https://ieeexplore.ieee.org/document/8418602) (May 2018)
* :notebook: [Unknown malcode detection using OPCODE representation](http://link.springer.com/10.1007/978-3-540-89900-6_21) (December 2008)
* :notebook: [A unpacking and reconstruction system-agunpacker](https://ieeexplore.ieee.org/document/5374512) (January 2009)
* :mortar\_board: [Unpacking framework for packed malicious executables](https://repositorio-aberto.up.pt/bitstream/10216/68815/2/25935.pdf) (July 2013)
* :closed\_book: [Unpacking malware in the real world: A step-by step guide](https://link.springer.com/chapter/10.1007/978-3-031-66245-4_13) (July 2024)  :star:
* :newspaper: [Unpacking techniques and tools in malware analysis](https://www.scientific.net/AMM.198-199.343) (September 2012)
* :notebook: [Unpacking virtualization obfuscators](https://dl.acm.org/doi/10.5555/1855876.1855877) (August 2009)
* :newspaper: [UnSafengine64: A safengine unpacker for 64-Bit Windows Environments and detailed analysis results on safengine 2.4.0](https://doi.org/10.3390/s24030840) (January 2024)  :star:
* :mortar\_board: [Unsupervised clustering machine learning on packed executable](https://dial.uclouvain.be/memoire/ucl/en/object/thesis%3A35687) (June 2022)
* :newspaper: [UnThemida: Commercial obfuscation technique analysis with a fully obfuscated program](https://onlinelibrary.wiley.com/doi/abs/10.1002/spe.2622) (July 2018)
* :newspaper: [Unveiling malware visual patterns: A self-analysis perspective](https://doi.org/10.1109/TIFS.2025.3611649) (September 2025)  :star:
* :newspaper: [Using entropy analysis to find encrypted and packed malware](https://ieeexplore.ieee.org/document/4140989) (March 2007)
* :notebook: [VABox: A virtualization-based analysis framework of virtualization-obfuscated packed executables](https://link.springer.com/chapter/10.1007/978-3-030-78621-2_6) (June 2021)
* :bookmark: [ViPER: Vision-based packing-aware encoder for robust malware detection](https://arxiv.org/abs/2606.12949) (June 2026)  :star:
* :notebook: [VMAttack: Deobfuscating virtualization-based packed binaries](https://dl.acm.org/doi/10.1145/3098954.3098995) (August 2017)
* :notebook: [VMHunt: A verifiable approach to partially-virtualized binary code simplification](https://dl.acm.org/doi/10.1145/3243734.3243827) (October 2018)
* :notebook: [VMORPH: A virtualization/Metamorphic framework for binary obfuscation and intellectual property protection](https://ceur-ws.org/Vol-3962/paper22.pdf) (February 2025)  :star:
* :notebook: [VMRe: A reverse framework of virtual machine protection packed binaries](https://ieeexplore.ieee.org/document/8923473) (June 2019)
* :newspaper: [Watermarking, tamper-proofing, and obfuscation - Tools for software protection](http://ieeexplore.ieee.org/document/1027797/) (August 2002)
* :newspaper: [Wavelet decomposition of software entropy reveals symptoms of malicious code](https://linkinghub.elsevier.com/retrieve/pii/S2352664516300220) (December 2016)
* :notebook: [When malware is packin' heat; limits of machine learning classifiers based on static analysis features](https://www.ndss-symposium.org/wp-content/uploads/2020/02/24310.pdf) (January 2020)  :star2: :star2: :star2:
* :newspaper: [Would you mind hiding my malware? Building malicious Android apps with stegopack](https://doi.org/10.1016/j.pmcj.2025.102060) (June 2025)  :star:
* :newspaper: [WYSINWYX: What you see is not what you execute](https://dl.acm.org/doi/10.1145/1749608.1749612) (August 2010)
* :newspaper: [x64Unpack: Hybrid emulation unpacker for 64-bit Windows Environments and detailed analysis results on VMProtect 3.4](https://ieeexplore.ieee.org/document/9139515) (July 2020)  :star:
* :notebook: [Xunpack: Cross-Architecture unpacking for Linux IoT malware](https://dl.acm.org/doi/10.1145/3607199.3607214) (October 2023)  :star:
* :notebook: [xVMP: An LLVM-based code virtualization obfuscator](https://doi.org/10.1109/SANER56733.2023.00082) (March 2023)

<p align="center"><a href="#top"><img src="https://img.shields.io/badge/Back%20to%20top--lightgrey?style=social" alt="Back to top" height="20"/></a></p>

## :bookmark\_tabs: Datasets

* [theZoo](https://github.com/ytisf/theZoo) ⭐ 13,684 | 🐛 89 | 🌐 Python | 📅 2026-12-30 - Project created to make the possibility of malware analysis open and available to the public.
* [Malware Archive](https://github.com/jstrosch/malware-samples) ⭐ 1,696 | 🐛 1 | 🌐 HTML | 📅 2024-01-13 - Malware samples, analysis exercises and other interesting resources.
* [Ember](https://github.com/elastic/ember) ⚠️ Archived - Collection of features from PE files that serve as a benchmark dataset for researchers.
* [SOREL](https://github.com/sophos-ai/SOREL-20M) ⭐ 714 | 🐛 14 | 🌐 Python | 📅 2021-04-07 - Sophos-ReversingLabs 20 Million dataset.
* [Ember2024](https://github.com/futurecomputing4ai/ember2024) ⭐ 182 | 🐛 18 | 🌐 Python | 📅 2025-08-22 - Update to the EMBER2017 and EMBER2018 datasets.
* [BODMAS](https://github.com/whyisyoung/BODMAS) ⭐ 101 | 🐛 2 | 🌐 Python | 📅 2026-07-13 - Code for our DLS'21 paper - BODMAS: An Open Dataset for Learning based Temporal Analysis of PE Malware.
* [Packware](https://github.com/ucsb-seclab/packware) ⭐ 91 | 🐛 1 | 🌐 Python | 📅 2024-06-17 - Datasets and codes that are needed to reproduce the experiments in the paper "When Malware is Packing Heat".
* [MaleX](https://github.com/Mayachitra-Inc/MaleX) ⭐ 57 | 🐛 0 | 🌐 HTML | 📅 2026-02-17 - Curated dataset of malware and benign Windows executable samples for malware researchers containing 1,044,394 Windows executable binaries and corresponding image representations with 864,669 labelled as malware and 179,725 as benign.
* [Dataset of Packed PE](https://github.com/packing-box/dataset-packed-pe) ⭐ 52 | 🐛 0 | 🌐 Python | 📅 2026-01-24 - Sanitized version of the original dataset, PackingData, removing packed samples from the Notpacked folder but also samples in packer folders that failed to be packed (having a same hash as the original unpacked executable).
* [RCE Lab](https://github.com/apuromafo/RCE_Lab) ⭐ 47 | 🐛 0 | 🌐 HTML | 📅 2026-09-12 - Crackme's, keygenme's, serialme's ; the "tuts4you" folder contains many packed binaries.
* [Dataset of Packed ELF](https://github.com/packing-box/dataset-packed-elf) ⭐ 23 | 🐛 0 | 📅 2026-01-24 - Compilation of packed ELF samples.
* [PackingData](https://github.com/chesvectain/PackingData) ⭐ 16 | 🐛 0 | 📅 2019-08-22 - Original dataset with sample PE files packed with a large variety of packers, including ASPack, BeRoEXEPacker, exe32pack, eXpressor, FSG, JDPack, MEW, Molebox, MPRESS, Neolite, NSPack, Pckman, PECompact, PEtite, RLPack, UPX, WinUpack, Yoda's Crypter and Yoda's Protector.
* [FFRI Dataset Scripts](https://github.com/FFRI/ffridataset-scripts) ⭐ 14 | 🐛 3 | 🌐 Python | 📅 2026-08-28 - Make datasets like FFRI Dataset.
* [Contagio](https://contagiodump.blogspot.com) - Collection of the latest malware samples, threats, observations, and analyses.
* [CyberCrime](https://cybercrime-tracker.net/vx.php) - C² tracking and malware database.
* [Malfease](https://web.archive.org/web/20141221153307/http://malfease.oarci.net) - Dataset of about 5,000 packed malware samples.
* [Malheur](https://web.archive.org/web/20240928172928/https://www.sec.cs.tu-bs.de/data/malheur) - Contains the recorded behavior of malicious software (malware) and has been used for developing methods for classifying and clustering malware behavior (see the JCS article from 2011).
* [Malicia](https://web.archive.org/web/20220615143940/http://malicia-project.com/dataset.html) - Dataset of 11,688 malicous PE files collected from 500 drive-by download servers over a period of 11 months in 2013 (DISCONTINUED).
* [MalShare](https://malshare.com) - Free Malware repository providing researchers access to samples, malicious feeds, and Yara results.
* [The Malware Museum](https://archive.org/details/malwaremuseum) - Collection of malware programs, usually viruses, that were distributed in the 1980s and 1990s on home computers.
* [MalwareBazaar](https://bazaar.abuse.ch/browse) - Project operated by abuse.ch aimed to collect and share malware samples, helping IT-security researchers and threat analysts protecting their constituency and customers from cyber threats.
* [MalwareGallery](https://www.malwaregallery.com) - Yet another malware collection in the Internet.
* [MalwareSamples](https://github.com/MalwareSamples) - Bringing you the best of the worst files on the Internet.
* [MalwareTips](https://malwaretips.com) - Community-driven platform providing the latest information and resources on malware and cyber threats.
* [OARC Malware Dataset](https://www.dns-oarc.net) - Semi-public dataset of 3,467 samples captured in the wild from Sep 2005 to Jan 2006 by mail traps, user submissions, honeypots and other sources aggregated by the OARC, available to qualified academic and industry researchers upon request.
* [Open Malware Project](https://web.archive.org/web/20190116100735/http://www.offensivecomputing.net/) - Online collection of malware samples (formerly Offensive Computing).
* [Runtime Packers Testset](https://www.researchgate.net/publication/268030543_Runtime_Packers_The_Hidden_Problem) - Dataset of 10 common Malware files, packed with about 40 different runtime packers in over 500 versions and options, with a total of about 5,000 samples.
* [SAC](https://www.sac.sk/files.php?d=7\&l=) - Slovak Antivirus Center, non-commercial project of AVIR and ESET companies ; contains packers, detectors and unpackers.
* [ViruSign](https://web.archive.org/web/20200615094642/http://www.virusign.com/) - Another online malware database.
* [VirusSamples](https://www.virussamples.com) - Best of the worst kind of files on the Internet.
* [VirusShare](https://virusshare.com) - Virus online database with more than 44 millions of samples.
* [VirusSign](https://www.virussign.com) - Giant database dedicated to combating malware in the digital world.
* [VirusTotal](https://www.virustotal.com/gui/) - File analysis Web service for detecting malware.
* [VX Heaven](https://web.archive.org/web/20170817143838/http://vxheaven.org/) - Site dedicated to providing information about computer viruses.
* [VX Underground](https://vx-underground.org/Samples) - PL-CERT based open source MWDB python application holding a malware database containing every APT sample from 2010 and over 7.5M maliciousbinaries.
* [VXvault](http://vxvault.net/ViriList.php) - Online malware database.
* [WildList](https://web.archive.org/web/20220927214837/http://www.wildlist.org/CurrentList.txt) - Cooperative listing of malwares reported as being in the wild by security professionals.

<p align="center"><a href="#top"><img src="https://img.shields.io/badge/Back%20to%20top--lightgrey?style=social" alt="Back to top" height="20"/></a></p>

## :package: Packers

### After 2010

* [ConfuserEx](https://github.com/mkaring/ConfuserEx) ⭐ 2,920 | 🐛 103 | 🌐 C# | 📅 2024-06-07 - An open-source, free protector for .NET applications.
* [PEzor](https://github.com/phra/PEzor) ⭐ 2,157 | 🐛 9 | 🌐 C | 📅 2024-02-03 - Open-Source Shellcode & PE Packer.
* [Amber](https://github.com/EgeBalci/amber/releases) ⭐ 1,457 | 🐛 5 | 🌐 Go | 📅 2024-02-22 - Position-independent(reflective) PE loader that enables in-memory execution of native PE files(EXE, DLL, SYS).
* [Crinkler](https://github.com/runestubbe/Crinkler) ⭐ 1,312 | 🐛 7 | 🌐 C++ | 📅 2026-08-05 - Compressing linker for Windows, specifically targeted towards executables with a size of just a few kilobytes.
* [ProtectMyTooling](https://github.com/mgeeky/ProtectMyTooling) ⭐ 1,116 | 🐛 4 | 🌐 PowerShell | 📅 2025-10-14 - Multi-Packer wrapper letting us daisy-chain various packers, obfuscators and other Red Team oriented weaponry.
* [ELFkickers](https://github.com/BR903/ELFkickers) ⭐ 625 | 🐛 5 | 🌐 C | 📅 2024-11-07 - A collection of programs that access and manipulate ELF files.
* [BangCle](https://github.com/woxihuannisja/Bangcle) ⭐ 407 | 🐛 7 | 🌐 C++ | 📅 2018-08-02 - Protection tool using the second generation Android Hardening Protection, loading the encrypted DEX file from memory dynamically.
* [PE-Packer](https://github.com/czs108/PE-Packer) ⭐ 367 | 🐛 5 | 🌐 C | 📅 2024-10-22 - Simple packer for Windows 32-bits PE files.
* [Astral-PE](https://github.com/DosX-dev/Astral-PE) ⭐ 360 | 🐛 0 | 🌐 C# | 📅 2025-04-26 - Low-level mutator (Headers/EP obfuscator) for native Windows PE files (x32/x64).
* [Pakkero](https://github.com/89luca89/pakkero) ⭐ 281 | 🐛 3 | 🌐 Go | 📅 2023-01-16 - Binary packer written in Go made for fun and educational purpose.
* [Ezuri](https://github.com/guitmz/ezuri/blob/master/ezuri.go) ⭐ 280 | 🐛 1 | 🌐 Go | 📅 2025-02-25 - A Simple Linux ELF Runtime Crypter.
* [ASM Guard](https://github.com/DosX-dev/ASM-Guard) ⭐ 275 | 🐛 0 | 📅 2026-10-15 - Packer utility for compressing and complicating reversing compiled native code (native files), protecting resources, adding DRM, and packing into an optimized loader.
* [TinyLoad](https://github.com/iamsopotatoe-coder/TinyLoad) ⭐ 215 | 🐛 1 | 🌐 C++ | 📅 2026-12-28 - Simple PE packer for Windows that compresses and encrypts executables with a custom virtual machine into a self-extracting stub.
* [MidgetPack](https://github.com/arisada/midgetpack) ⭐ 210 | 🐛 6 | 🌐 C | 📅 2014-07-29 - ELF binary packer, such as burneye, upx or other tools.
* [Origami](https://github.com/dr4k0nia/Origami) ⭐ 177 | 🐛 1 | 🌐 C# | 📅 2023-01-14 - Packer compressing .net assemblies, (ab)using the PE format for data storage.
* [ELFCrypt](https://github.com/droberson/ELFcrypt) ⭐ 134 | 🐛 1 | 🌐 C | 📅 2020-09-10 - Simple ELF crypter using RC4 encryption.
* [Silent-Packer](https://github.com/SilentVoid13/Silent_Packer) ⭐ 123 | 🐛 6 | 🌐 C | 📅 2024-03-28 - Silent Packer is an ELF / PE packer written in pure C.
* [HimitsuShell](https://github.com/HimitsuShell/HimitsuShell) ⭐ 121 | 🐛 0 | 🌐 Shell | 📅 2026-12-08 - A shell script protector that converts shell scripts into binaries with an embedded interpreter, obfuscation, and anti-debug protections (shc alternative).
* [SimpleDPack](https://github.com/YuriSizuku/SimpleDpack) ⭐ 118 | 🐛 0 | 🌐 C | 📅 2023-01-17 - A very simple windows EXE packing tool for learning or investigating PE structure.
* [sherlocked](https://github.com/elfmaster/sherlocked) ⭐ 105 | 🐛 1 | 🌐 Objective-C | 📅 2014-10-30
* [ps2-packer](https://github.com/ps2dev/ps2-packer) ⭐ 83 | 🐛 0 | 🌐 C | 📅 2026-10-08 - Create packed ELF files to run on the PS2.
* [oplzkwp](https://github.com/tweksteen/oplzkwp) ⭐ 72 | 🐛 1 | 🌐 C | 📅 2015-08-14 - Library for ELF obfuscation ; it uses PRESENT and blake244 to encrypt your payload on the fly.
* [Hyperion](https://github.com/nullsecuritynet/tools/tree/main/binary/hyperion) ⭐ 70 | 🐛 2 | 🌐 Python | 📅 2026-10-13
* [hXOR-Packer](https://github.com/rurararura/hXOR-Packer) ⭐ 68 | 🐛 2 | 🌐 C++ | 📅 2021-09-11 - PE packer with Huffman compression and XOR encryption.
* [NetCrypt](https://github.com/friedkiwi/netcrypt) ⭐ 61 | 🐛 1 | 🌐 C# | 📅 2018-11-04 - A proof-of-concept packer for .NET executables, designed to provide a starting point to explain the basic principles of runtime packing.
* [ELF-Packer](https://github.com/glen-mac/ELF-Packer) ⭐ 59 | 🐛 2 | 🌐 Python | 📅 2018-03-08 - Simple Polymorphic x86\_64 Runtime Code Segment Cryptor.
* [theArk](https://github.com/aaaddress1/theArk) ⭐ 54 | 🐛 0 | 🌐 C++ | 📅 2019-11-18 - Windows x86 PE Packer In C++.
* [PePacker](https://github.com/SamLarenN/PePacker) ⭐ 50 | 🐛 1 | 🌐 C++ | 📅 2017-05-28 - Simple PE Packer Which Encrypts .text Section I release a simple PE file packer which encrypts the .text section and adds a decryption stub to the end of the last section.
* [Papaw](https://github.com/dimkr/papaw) ⭐ 49 | 🐛 0 | 🌐 C | 📅 2022-05-16 - Permissively-licensed packer for ELF executables using LZMA Zstandard or Deflate compression.
* [Eronona-Packer](https://github.com/Eronana/packer) ⭐ 48 | 🐛 0 | 🌐 C++ | 📅 2020-02-19 - This is a packer for exe under win32.
* [m0dern\_p4cker](https://github.com/n4sm/m0dern_p4cker) ⭐ 42 | 🐛 0 | 🌐 C | 📅 2021-03-19 - Just a modern packer for elf binaries ( works on Linux executables only ).
* [ELF Packer](https://github.com/telepath9000/elf-packer) ⭐ 38 | 🐛 1 | 🌐 C | 📅 2025-03-06 - Encrypts 64-bit elf files that decrypt at runtime.
* [ELFuck](https://github.com/timhsutw/elfuck) ⭐ 32 | 🐛 0 | 🌐 C | 📅 2015-12-14 - ELF packer for i386 original version from sk2 by sd.
* [Woody Wood Packer](https://github.com/Jibus22/woody_woodpacker) ⭐ 25 | 🐛 0 | 🌐 C | 📅 2022-09-11 - ELF packer - encrypt and inject self-decryption code into executable ELF binary target.
* [Ward](https://github.com/ex0dus-0x/ward) ⭐ 24 | 🐛 1 | 🌐 Go | 📅 2023-08-16 - Simple implementation of an ELF packer that creates stealthy droppers for loading malicious ELFs in-memory.
* [Backpack](https://github.com/Enelg52/Backpack) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2022-05-01
* [LZPACK](https://github.com/johnsonjh/lzpack) ⭐ 13 | 🐛 0 | 🌐 C | 📅 2026-09-21 - PopCom!-compatible CP/M-80 executable compressor in ANSI C, runs on 48K CP/M-80, CP/M-86, MS-DOS, UNIX, and other platforms.
* [xorPacker](https://github.com/nqntmqmqmb/xorPacker) ⭐ 13 | 🐛 0 | 🌐 C# | 📅 2020-08-10 - Simple packer working with all PE files which cipher your exe with a XOR implementation.
* [XyrisPack](https://github.com/01Xyris/XyrisPack) ⭐ 12 | 🐛 0 | 🌐 Assembly | 📅 2024-11-18
* [PE-Toy](https://github.com/r0ngwe1/petoy) ⭐ 10 | 🐛 1 | 🌐 Assembly | 📅 2016-12-26 - A PE file packer.
* [pocrypt](https://github.com/picoflamingo/pocrypt) ⭐ 10 | 🐛 0 | 🌐 C | 📅 2017-12-14 - Naive Proof of Concept Crypter for GNU/Linux ELF64.
* [zELF](https://github.com/seb3773/zelf) ⭐ 10 | 🐛 0 | 🌐 C | 📅 2026-01-30 - A modular ELF64 packer for Linux x86\_64 featuring 22 compression codecs, ML-based codec selection, and support for both static and PIE binaries.
* [Pakr](https://github.com/iangcarroll/pakr) ⚠️ Archived - In-memory packer for macOS Mach-O bundles.
* [Simple-PE32-Packer](https://github.com/z3r0d4y5/Simple-PE32-Packer) ⭐ 9 | 🐛 0 | 🌐 C++ | 📅 2018-09-03 - Simple PE32 Packer with aPLib compression library.
* [Alienyze](https://alienyze.com) - Advanced software protection and security for Windows 32-bit executables.
* [Alternate EXE Packer](https://www.alternate-tools.com/pages/c_exepacker.php) - Compression tool for executable files (type EXE) or DLL's relying on UPX 3.96.
* [Andromeda](https://blog.morphisec.com/andromeda-tactics-analyzed) - Custom packer used in malware campaigns using RunPE techniques for evading AV mitigation methods.
* [APKProtect](https://sourceforge.net/projects/apkprotect) - APK encryption and shell protection supporting Java and C++.
* [Armadillo](https://web.archive.org/web/20030324043555/https://www.exetools.com/files/protectors/win/armd252b2.zip) - Incorporates both a license manager and wrapper system for protecting PE files.
* [ASPack](http://www.aspack.com/aspack.html) - Advanced solution created to provide Win32 EXE file packing and to protect them against non-professional reverse engineering.
* [ASProtect 32](http://www.aspack.com/asprotect32.html) - Multifunctional EXE packing tool designed for software developers to protect 32-bit applications with in-built application copy protection system.
* [ASProtect 64](http://www.aspack.com/asprotect64.html) - Tool for protecting 64-bit applications and .NET applications for Windows against unauthorized use, industrial and home copying, professional hacking and analysis of software products distributed over the Internet and on any physical media.
* [AutoIT](https://www.autoitscript.com/site) - Legitimate executable encryption service.
* [AxProtector](https://www.wibu.com/us/products/protection-suite/axprotector.html) - Encrypts the complete software you aim to protect, and shields it with a security shell, AxEngine, best-of-breed anti-debugging and anti-disassembly methods are then injected into your software.
* [Bero](https://blog.rosseaux.net/page/875fbe6549aa072b5ee0ac9cefff4827/BeRoEXEPacker) - BEP (Bero EXE Packer) for 32-bit windows executables.
* [BIN-crypter](https://www.autoitscript.com/forum/topic/129383-bin-crypter/) - EXE protection software against crackers and decompilers.
* [BoxedApp Packer](https://www.boxedapp.com/boxedapppacker)
* [ChaosProtector](https://chaosprotector.com) - Post-build protector for Windows x86/x64 PE and Linux ELF64 binaries: virtualization of selected functions (chosen by name from PDB, COFF or MAP symbols), obfuscation, string encryption and anti-debugging.
* [Code Virtualizer](https://www.oreans.com/CodeVirtualizer.php) - Powerful code obfuscation system for Windows, Linux and macOS applications that helps developers to protect their sensitive code areas against Reverse Engineering with very strong obfuscation code, based on code virtualization.
* [DarkCrypt](https://totalcmd.net/plugring/darkcrypttc.html) - Simply and powerful plugin for Total Commander used for file encryption using 100 algorithms and 5 modes.
* [DexGuard](https://www.guardsquare.com/en/products/dexguard) - Android app obfuscation & security protocols for mobile app protection.
* [DexProtector](https://dexprotector.com/) - Multi-layered RASP solution that secures your Android and iOS apps against static and dynamic analysis, illegal use and tampering.
* [DotBundle](https://web.archive.org/web/20160508074421/http://www.dotbundle.com:80/download.html) - GUI tool to compress, encrypt ad password-protect a .NET application or embed .NET libraries.
* [DotNetZ](https://www.softpedia.com/get/Programming/Packers-Crypters-Protectors/NETZ.shtml) - Straightforward and lightweight, command-line piece of software written in C that allows you to compress and pack Microsoft .NET Framework executable files.
* [ElecKey](https://www.sciensoft.com) - Suite of software and tools that offer a complete solution for software protection, copy protection, and license management.
* [ELF-Encrypter](https://elf-encrypter.sourceforge.net/) - Collection of programs to encrypt ELF binaries using various algorithms.
* [Enigma Protector](https://www.enigmaprotector.com) - Professional system for executable files licensing and protection.
* [Enigma Virtual Box](https://www.enigmaprotector.com/en/aboutvb.html) - Application virtualization system for Windows.
* [EXE Bundle](https://exebundle.software.informer.com/3.1) - Bundles application files into a single PE32 file.
* [GzExe](https://git.savannah.gnu.org/cgit/gzip.git) - Utility that allows to compress executables as a shell script.
* [LIAPP](https://liapp.lockincomp.com) - Easiest and most powerful mobile app security solution.
* [LM-X License Manager](https://www.x-formation.com/lm-x-license-manager) - Lets you protect your products against piracy by enforcing various levels of security, save time, and reduce business risks.
* [MPRESS](https://www.autohotkey.com/mpress/mpress_web.htm) - Compresses (using LZMA) and protects PE, .NET or Mach-O programs against reverse engineering.
* [.netshrink](https://www.pelock.com/products/netshrink) - Executable compressor for your Windows or Linux .NET application executable file using LZMA.
* [Obsidium](https://www.obsidium.de/product/sps/download) - Feature-rich professional software protection and licensing system designed as a cost effective and easy to implement, yet reliable and non-invasive way to protect your 32- and 64-bit Windows software applications and games from reverse engineering.
* [OS-X\_Packer](https://web.archive.org/web/20200929161737/https://github.com/AlysonBee/OSX_Packer) - Binary packer for the Mach-O file format.
* [PELock](https://www.pelock.com) - Software protection system for Windows executable files ; protects your applications from tampering and reverse engineering, and provides extensive support for software license key management, including support for time trial periods.
* [PEShield](https://webscene.ir/tools/show/PE-SHIELD-0.25) - PE-SHiELD is a program, which encrypts 32-bit Windows EXE files, leaving them still executable.
* [PESpin](http://downloads.fyxm.net/PESpin-95477.html)
* [PEtite](https://www.un4seen.com/petite/) - Free Win32 (Windows 95/98/2000/NT/XP/Vista/7/etc) executable (EXE/DLL/etc) compressor.
* [PEzoNG](https://www.youtube.com/watch?v=RZAWSCesiSs) - Framework for automatically creating stealth binaries that target a very low detection rate in a Windows environment.
* [RapidEXE](https://sourceforge.net/projects/rapidexe) - Simple and efficient way to convert a PHP/Python script to a standalone executable.
* [Smart Packer](https://www.smartpacker.nl) - Packs 32 & 64bit applications with DLLs, data files, 3rd party run-time into one single executable that runs instantly, with no installs or hassles.
* [Squishy](https://logicoma.io/squishy) - Modern packer developed for 64kb demoscene productions, targets 32bit and 64bit executables.
* [Themida](https://www.oreans.com/themida.php) - From Renovo paper: Themida converts the original x86 instructions into virtual instructions in its own randomized instruction set, and then interpret these virtual instructions at run-time.
* [UPX](https://upx.github.io/) - Ultimate Packer for eXecutables.
* [VirtualMachineObfuscationPoC](https://web.archive.org/web/20231226141018/https://github.com/eaglx/VirtualMachineObfuscationPoC) - Obfuscation method using virtual machine.
* [VMProtect](https://vmpsoft.com/products/vmprotect) - Protects code by executing it on a virtual machine with non-standard architecture that makes it extremely difficult to analyze and crack the software.
* [ZProtect](http://www.jiami.net) - Renames metadata entities and supports advanced obfuscation methods that harden protection scheme and foil reverse engineering altogether.

<p align="center"><a href="#top"><img src="https://img.shields.io/badge/Back%20to%20top--lightgrey?style=social" alt="Back to top" height="20"/></a></p>

### Between 2000 and 2010

* [20to4](http://20to4.net) - Executable compressor that is able to stuff about 20k of finest code and data into less than 4k.
* [ACProtect](https://www.yaldex.com/Bestsoft/Utilities/acprotect.htm) - Application that allows to protect Windows executable files against piracy, using RSA to create and verify the registration keys and unlock code.
* [AHPack](https://www.delphibasics.info/home/delphibasicscounterstrikewireleases/ahpacker01byfeuerraderahteam) - PE and PE+ file packer.
* [Application Protector](https://sourceforge.net/projects/balaji/) - Tool for protecting Windows applications.
* [AT4RE Protector](https://en.52yma.com/thread-5444-1-1.html) - Very simple PE files protector programmed in ASM.
* [AverCryptor](https://web.archive.org/web/20071012084924/http://secnull.org) - Small and very handy utility designed to encrypt notes in which you can store any private information - it helps to hide your infection from antiviruses.
* [BurnEye](https://packetstormsecurity.com/files/29691/burneye-1.0-linux-static.tar.gz.html) - ELF encryption program, x86-linux binary.
* [ByteBoozer](https://csdb.dk/release/?id=33093) - Commodore 64 executable packer.
* [cryptelf](https://packetstormsecurity.com/files/30886/cryptelf.c.html) - Modifies binary by appending code to handle runtime decryption, changing the program EP and changing the .note segment to LOAD ; encrypts the .text section by XORing its bytes with a key.
* [CryptExec](http://phrack.org/issues/63/13.html) - Next-generation runtime binary encryption using on-demand function extraction.
* [EXE Guarder](http://www.exeicon.com/exeguarder) - Licensing tool for PE files allowing to compress and specify a password notice.
* [EXE Wrapper](https://web.archive.org/web/20160331144211/http://533soft.com/exewrapper) - Protects any EXE file with a password from non-authorized execution.
* [Exe32Pack](https://exe32pack.apponic.com/) - Compresses Win32 EXEs, DLLs, etc and dynamically expands them upon execution.
* [EXECryptor](https://execryptor.freedownloadscenter.com/windows) - Protects EXE programs from reverse engineering, analysis, modifications and cracking.
* [ExeFog](https://www.delphibasics.info/home/delphibasicscounterstrikewireleases/exefog11-executablepackerbybagie) - Simple Win32 PE files packer.
* [eXPressor](https://www.cgsoftlabs.ro/express.html) - Used as a compressor this tool can compress EXE files to half their normal size.
* [FSG](https://web.archive.org/web/20030324043555/https://www.exetools.com/files/compressors/win/fsg.zip) - *Fast Small Good*, perfect compressor for small exes, eg.
* [GHF Protector](https://www.delphibasics.info/home/delphibasicscounterstrikewireleases/ghfprotector10) - Executable packer / protector based on open source engines Morphine and AHPack.
* [HackStop](https://defacto2.net/f/a520164?packer=hs) - EXE and COM programs encrypter and protector.
* [Kkrunchy](http://www.farbrausch.de/~fg/kkrunchy) - Small exe packer primarily meant for 64k intros.
* [Laturi](http://laturi.haxor.fi) - Linker and compressor intended to be used for macOS 1k, 4k and perhaps 64K intros.
* [mPack](https://blog.fearcat.in/a?ID=00050-86a031da-e36f-4409-9a08-d3d993dbf8f5) - Mario PACKersimple Win32 PE Executable compressor.
* [NSPack](https://nspack.apponic.com) - 32/64-bits exe, dll, ocx, scr Windows program compressor.
* [NTPacker](https://hacking-software-free-download.blogspot.com/2013/02/nt-packer-v21.html) - PE file packer relying on aPlib for compression and/or XOR for encryption.
* [PECompact](http://www.bitsum.com/pec2.asp) - Windows executable compressor featuring third-party plug-ins offering protection against reverse engineering.
* [RDMC](https://www.sac.sk/download/pack/rdm006be.zip) - DMC algorithm based packer.
* [RLPack](https://web.archive.org/web/20070527132336/http://rlpack.jezgra.net) - Compresses your executables and dynamic link libraries in a way that keeps them small and has no effect on compressed file functionality.
* [RSCC](https://defacto2.net/f/a520164?packer=rscc) - ROSE Super COM Crypt ; polymorph cryptor for files greater than 300-400B and smaller than 60kB.
* [RUCC](https://defacto2.net/f/a520164?packer=rucc) - ROSE Ultra COM Compressor ; COM and EXE compression utility based on 624.
* [Sentinel HASP Envelope](https://cpl.thalesgroup.com/en-gb/software-monetization/all-products/sentinel-hasp) - Wrapping application that protects the target application with a secure shield, providing a means to counteract reverse engineering and other anti-debugging measures.
* [sePACKER](https://sourceforge.net/projects/sepacker/) - Simple Executable Packer is compressing executables' code section inorder to decrease size of binary files.
* [Shiva](https://packetstormsecurity.com/files/31087/shiva-0.95.tar.gz.html) - Tool to encrypt ELF executables under Linux.
* [tElock](https://www.softpedia.com/get/Programming/Packers-Crypters-Protectors/Telock.shtml) - Practical tool that intends to help developers who want to protect their work and reduce the size of the executable files.
* [TTProtect](https://web.archive.org/web/20081218083606/http://www.ttprotect.com/en/index.htm) - Professional protection tool designed for software developers to protect their PE applications against illegal modification or decompilation.
* [UPack](https://www.sac.sk/download/pack/upack399.rar) - Compresses Windows PE file.
* [UPX-Scrambler](https://defacto2.net/f/a520164?packer=upxs) - Scrambler for files packed with UPX (up to 1.06) so that they cannot be unpacked with the '-d' option.
* [WinUpack](https://www.sac.sk/download/pack/wupck039.zip) - Graphical interface for Upack, a command-line program used to create self-extracting archives from Windows PE files.
* [x86.Virtualizer](http://rewolf.pl) - x86 Virtualizer.
* [XComp](http://www.soft-lab.de/JoKo/index_old.htm) - PE32 image file packer and rebuilder.
* [Yoda Crypter](https://sourceforge.net/projects/yodap/files/Yoda%20Crypter/1.3/yC1.3.zip/download) - Supports polymorphic encryption, softice detection, anti-debug API's, anti-dumping, etc, encrypts the Import Table and erases PE Header.
* [Yoda Protector](http://yodap.sourceforge.net) - Free, open source, Windows 32-bit software protector.

<p align="center"><a href="#top"><img src="https://img.shields.io/badge/Back%20to%20top--lightgrey?style=social" alt="Back to top" height="20"/></a></p>

### Before 2000

* [Morphine](https://github.com/bowlofstew/rootkit.com/blob/master/hf/Morphine27) ⭐ 307 | 🐛 1 | 🌐 Pascal | 📅 2016-10-05 - Application for PE files encryption.
* [32Lite](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/dos/32lte02d.zip) - Compression tool for executable files created with Watcom C/C++ compiler.
* [624](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/dos/624-11.zip) - COM packer that can compress COM programs shorter than 25000 bytes.
* [ABK Scrambler](https://defacto2.net/f/a520164?packer=abk-scrambler) - COM file scrambler and protector recoded from ABKprot.
* [AEP](https://defacto2.net/f/a520164?packer=aep) - Addition Encode-Protective for COM and EXE file.
* [AINEXE](https://defacto2.net/f/a520164?packer=ainexe) - DOS executable packer (part of the AIN Archiver suite).
* [aPack](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/dos/apack099.zip) - 16-bit real-mode DOS executable ( .EXE and .COM ) compressor.
* [AVPack](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/dos/avpck122.zip) - Encrypts EXE or COM files so that they'll be able to start on your PC only.
* [AXE](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/dos/axe22.zip) - Program compression utility.
* [BIN-Lock](https://defacto2.net/f/a520164?packer=bin-lock) - COM file scrambler for preventing reverse engineering.
* [BitLok](https://defacto2.net/f/a520164?packer=bitlok) - COM and EXE file protector.
* [CauseWay Compressor](https://gitlab.com/tkchia/causeway) - DOS EXE compressor.
* [CC Pro](https://defacto2.net/f/a520164?packer=ccpro) - COM and EXE executable file compression utility.
* [CEXE](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/win/cexe10a.zip) - Compresses an input EXE into a smaller executable (only runs on WinNT, Win2000 and above - won't run on Win95 or Win98).
* [COMProtector](https://defacto2.net/f/a520164?packer=comprotector) - Adds a security envelope around DOS .COM files by randomly encrypting it and adding several anti-debugging tricks.
* [CrackStop](https://defacto2.net/f/a520164?packer=crackstop) - Tool that creates a security  envelope around a DOS EXE file to protect it against crackers.
* [Crunch](https://defacto2.net/f/a520164?packer=crunch) - File encryptor for COM and EXE files.
* [EPack](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/dos/epack16.zip) - EXE and COM file compressor ; works with DOS/Windows95 files.
* [ExeGuard](https://defacto2.net/f/a520164?packer=exeguard) - DOS EXE files free protector using anti-debugging ticks to prevent hacking, analysis and unpacking.
* [EXELOCK 666](https://defacto2.net/f/a520164?packer=exelock666) - Utility for protecting .EXE files so no lamers can hack out the copyright.
* [Fire-Pack](http://files.dhs.nu/files_source/axe.zip?fire-pack)
* [FSE](https://defacto2.net/f/a520164?packer=fse) - Final Fantasy Security Envelope freeware for protecting COM and EXE progams.
* [Gardian Angel](https://defacto2.net/f/a520164?packer=gardian-angel) - COM and EXE encrypter and protector using a variety of anti-debugging tricks.
* [JMCryptExe](https://defacto2.net/f/a520164?packer=jmce) - DOS EXE encrypter.
* [LGLZ](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/dos/lglz104b.zip) - DOS EXE and COM file compressor using modified LZ77.
* [LzExe](https://defacto2.net/f/a520164?packer=lzexe) - MS-DOS executable file compressor.
* [Mask](https://defacto2.net/f/a520164?packer=mask) - Tool that prevents COM program from being cracked by using encryption and anti-debugging tricks.
* [Megalite](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/dos/megal120.zip) - MS-DOS executable file compressor.
* [Mess](https://defacto2.net/f/a520164?packer=mess) - This tool does the same as HackStop, with the exception that it is freeware for non-commercial use.
* [Neolite](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/win/neolte20.zip) - Compresses Windows 32-bit EXE files and DLLs.
* [PACK](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/dos/pack201.zip) - Executable files compressor.
* [Pack-Ice](http://files.dhs.nu/files_source/axe.zip?pack-ice)
* [PCShrink](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/win/pcsnk071.zip) - Windows 9x/NT executable file compressor relying on the aPLib compression library.
* [PE Diminisher](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/win/ped.zip) - Simple PE packer relying on the aPLib compression library.
* [PE-Protector](https://web.archive.org/web/20030324043555/https://www.exetools.com/files/protectors/win/pe-protector10.zip) - Encrypter/protector for Windows 9x/ME to protect executable files PEagainst reverse engineering or cracking with a very strong protection.
* [PEBundle](https://bitsum.com/pebundle.htm) - Physically attaches DLL(s) to an executable, resolving dependencies in memory.
* [PEPack](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/win/pepack10.zip) - PE compression tool based on the code of a newer version of PE-SHiELD.
* [PKlite](https://defacto2.net/f/a520164?packer=pklite) - Easy-to-use file compression program for compressing DOS and Windows executable files.
* [Pro-Pack](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/dos/pp219.zip) - DOS executable file compressor.
* [RERP](https://www.sac.sk/download/pack/rerp.rar) - ROSE's EXE Relocation Packer.
* [RJCrush](https://www.sac.sk/download/pack/rjc-beta.zip) - EXE and COM files compressor with the ability to compress overlays.
* [Scorpion](https://defacto2.net/f/a520164?packer=scorpion) - EXE and COM file encrypter and protector.
* [SecuPack](https://web.archive.org/web/20210119235522/https://www.exetools.com/files/compressors/win/secupack15.zip) - Win32 executable compressor.
* [Shrinker](https://www.sac.sk/download/pack/shrinker.exe) - Compresses (up to 70%) 16 and 32 bit Windows and real mode DOS programs.
* [SPack](https://www.sac.sk/download/pack/spack20.zip)
* [$PIRIT](https://defacto2.net/f/a520164?packer=%24pirit) - COM/EXE executable files polymorphic encryptor.
* [SysPack](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/dos/syspack.zip) - Device drivers compressor.
* [T-Pack](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/dos/tpack05.zip) - Executable COM-FILE  compressor (LZ77) optimized for small files like BBS-Addys or similar files.
* [TinyProg](https://www.sac.sk/download/pack/tinyp39.zip) - EXE and COM programs compressor.
* [TRAP](https://defacto2.net/f/a520164?packer=trap) - EXE and COM files encrypter and protector.
* [Vacuum](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/dos/vacuum.zip) - Runtime Compressor for DOS32 executables.
* [WinLite](https://www.sac.sk/download/pack/winlite1.zip) - Compresses Windows executables (such as Pklite, Diet or Wwpack) for executables programs under DOS.
* [WWPack](https://defacto2.net/f/a520164?packer=wwpack) - Squeezes EXE files, compresses relocation tables, optimizes headers, protects EXE files from hacking.
* [XE](https://defacto2.net/f/a520164?packer=xe) - PE32 image file packer and rebuilder.
* [XorCopy](https://defacto2.net/f/a520164?packer=xorcopy) - COM file XOR-based encrypter.
* [XORER](https://defacto2.net/f/a520164?packer=xorer) - COM file XOR-based encrypter.
* [XPA](https://web.archive.org/web/20060111104142/http://www.exetools.com/files/compressors/dos/xpa.zip) - DOS executable packer.
* [XPack](https://defacto2.net/f/a520164?packer=xpack) - EXE/COM/SYS executable file compressor.

<p align="center"><a href="#top"><img src="https://img.shields.io/badge/Back%20to%20top--lightgrey?style=social" alt="Back to top" height="20"/></a></p>

## :wrench: Tools

* [Angr](https://github.com/angr/angr) ⭐ 9,584 | 🐛 885 | 🌐 Python | 📅 2027-01-01 - Platform-agnostic binary analysis framework.
* [RetDec](https://github.com/avast/retdec) ⭐ 8,693 | 🐛 460 | 🌐 C++ | 📅 2026-05-26 - Retargetable machine-code decompiler based on LLVM.
* [de4dot](https://github.com/0xd4d/de4dot) ⚠️ Archived - .NET deobfuscator and unpacker.
* [Capa](https://github.com/mandiant/capa) ⭐ 6,578 | 🐛 407 | 🌐 Python | 📅 2026-12-25 - Open-source tool to identify capabilities in PE, ELF or .NET executable files.
* [LIEF](https://github.com/lief-project/LIEF) ⭐ 5,724 | 🐛 19 | 🌐 C++ | 📅 2026-12-29 - Library to Instrument Executable Formats ; Python package for parsing PE, ELF, Mach-O and DEX formats, modifying and rebuilding executables.
* [Triton](https://github.com/jonathansalwan/Triton) ⭐ 4,419 | 🐛 51 | 🌐 C++ | 📅 2026-12-29 - Dynamic binary analysis library.
* [DIE](https://github.com/horsicq/DIE-engine/releases) ⭐ 3,447 | 🐛 18 | 🌐 C++ | 📅 2027-01-01 - Detect It Easy ; Program for determining types of files.
* [PANDA](https://github.com/panda-re/panda) ⭐ 2,807 | 🐛 97 | 🌐 C | 📅 2026-11-11 - Platform for Architecture-Neutral Dynamic Analysis.
* [APKiD](https://github.com/rednaga/APKiD) ⭐ 2,665 | 🐛 82 | 🌐 YARA | 📅 2026-12-26 - Android application Identifier for packers, protectors, obfuscators and oddities - PEiD for Android.
* [Reko](https://github.com/uxmal/reko) ⭐ 2,649 | 🐛 164 | 🌐 C# | 📅 2026-12-19 - Free decompiler for machine code binaries.
* [Pefile](https://github.com/erocarrera/pefile) ⭐ 2,104 | 🐛 49 | 🌐 Python | 📅 2027-01-01 - Multi-platform Python module to parse and work with Portable Executable files.
* [yarGen](https://github.com/Neo23x0/yarGen) ⭐ 1,827 | 🐛 15 | 🌐 Python | 📅 2026-01-10 - Generator for YARA rules - The main principle is the creation of yara rules from strings found in malware files while removing all strings that also appear in goodware files.
* [de4js](https://github.com/lelinhtinh/de4js) ⚠️ Archived - JavaScript Deobfuscator and Unpacker.
* [.NET Deobfuscator](https://github.com/NotPrab/.NET-Deobfuscator) ⭐ 1,532 | 🐛 1 | 📅 2025-02-01 - List of .NET Deobfuscators and Unpackers.
* [PETools](https://github.com/petoolse/petools) ⭐ 1,211 | 🐛 10 | 📅 2025-10-21 - Old-school reverse engineering tool (with a long history since 2002) for manipulating PE files.
* [IDR](https://github.com/crypto2011/IDR) ⭐ 1,188 | 🐛 46 | 🌐 C++ | 📅 2023-08-09 - Interactive Delphi Reconstructor.
* [Android Unpacker](https://github.com/strazzere/android-unpacker) ⭐ 1,185 | 🐛 0 | 🌐 C | 📅 2020-01-20 - Presented at Defcon 22: Android Hacker Protection Level 0.
* [EXEInfo-PE](https://github.com/ExeinfoASL/ASL) ⭐ 1,164 | 🐛 8 | 📅 2026-12-11 - Fast detector for executable PE files.
* [Manalyze](https://github.com/JusticeRage/Manalyze) ⭐ 1,161 | 🐛 6 | 🌐 YARA | 📅 2026-12-31 - Robust parser for PE files with a flexible plugin architecture which allows users to statically analyze files in-depth.
* [Winbindex](https://github.com/m417z/winbindex) ⭐ 948 | 🐛 16 | 🌐 Python | 📅 2027-01-01 - An index of Windows binaries, including download links for executables such as EXE, DLL and SYS files.
* [MalUnpack](https://github.com/hasherezade/mal_unpack) ⭐ 852 | 🐛 2 | 🌐 C | 📅 2027-01-01 - Dynamic unpacker based on PE-sieve.
* [PEPack](https://github.com/mentebinaria/readpe) ⭐ 794 | 🐛 21 | 🌐 C | 📅 2026-08-25 - PE file packer detection tool, part of the Unix package "pev".
* [Unipacker](https://github.com/unipacker/unipacker) ⭐ 788 | 🐛 31 | 🌐 Python | 📅 2025-08-18 - Automatic and platform-independent unpacker for Windows binaries based on emulation.
* [PE-bear](https://github.com/hasherezade/pe-bear-releases) ⭐ 777 | 🐛 9 | 📅 2023-06-04 - Freeware reversing tool for PE files aimed to deliver fast and flexible “first view” for malware analysts, stable and capable to handle malformed PE files.
* [Gym-Malware](https://github.com/endgameinc/gym-malware) ⭐ 637 | 🐛 14 | 🌐 Python | 📅 2022-11-21 - This is a malware manipulation environment for OpenAI's gym.
* [PEFrame](https://github.com/guelfoweb/peframe) ⭐ 626 | 🐛 26 | 🌐 YARA | 📅 2022-08-08 - Tool for performing static analysis on PE malware and generic suspicious files.
* [PortEx](https://github.com/katjahahn/PortEx) ⭐ 546 | 🐛 0 | 🌐 Java | 📅 2026-10-21 - Java library for static malware analysis of PE files with a focus on PE malformation robustness and anomaly detection.
* [AVClass](https://github.com/malicialab/avclass) ⭐ 491 | 🐛 4 | 🌐 Python | 📅 2024-10-22 - Python tools to tag / label malware samples.
* [Malheur](https://github.com/rieck/malheur) ⭐ 377 | 🐛 1 | 🌐 C | 📅 2019-05-08 - Tool for the automatic analysis of malware behavior (recorded from malicious software in a sandbox environment).
* [PackerAttacker](https://github.com/BromiumLabs/PackerAttacker) ⭐ 273 | 🐛 3 | 🌐 C++ | 📅 2018-03-05 - Tool that uses memory and code hooks to detect packers.
* [SecML Malware](https://github.com/pralab/secml_malware) ⭐ 256 | 🐛 13 | 🌐 Python | 📅 2025-11-27 - Create adversarial attacks against machine learning Windows malware detectors.
* [PINdemonium](https://github.com/Phat3/PINdemonium) ⭐ 239 | 🐛 1 | 🌐 C++ | 📅 2016-07-30 - Unpacker for PE files exploiting the capabilities of PIN.
* [ShowStopper](https://github.com/CheckPointSW/showstopper) ⭐ 226 | 🐛 1 | 🌐 C++ | 📅 2026-03-31 - Tool to help malware researchers explore and test anti-debug techniques or verify debugger plugins or other solutions that clash with standard anti-debug methods.
* [VMHunt](https://github.com/s3team/VMHunt) ⭐ 185 | 🐛 1 | 🌐 C++ | 📅 2018-11-25 - Set of tools for analyzing virtualized binary code ; now only supports 32 bit traces.
* [PEiD (CLI)](https://github.com/packing-box/peid) ⭐ 154 | 🐛 0 | 🌐 Python | 📅 2026-10-25 - Python implementation of PEiD featuring an additional tool for making new signatures.
* [Cave-Finder](https://github.com/adamhlt/Cave-Finder) ⭐ 81 | 🐛 1 | 🌐 C++ | 📅 2026-11-22 - Tool to find code cave in PE image (x86 / x64) - Find empty space to place code in PE files.
* [Packing-Box](https://github.com/packing-box/docker-packing-box) ⭐ 70 | 🐛 7 | 🌐 YARA | 📅 2027-01-01 - Docker image gathering many packing-related tools and for making datasets of packed executables for use with machine learning.
* [FUU](https://github.com/crackinglandia/fuu) ⭐ 65 | 🐛 0 | 🌐 C++ | 📅 2013-07-27 - Fast Universal Unpacker.
* [PeLib](https://github.com/avast/pelib) ⚠️ Archived - PE file manipulation library.
* [Bintropy](https://github.com/packing-box/bintropy) ⭐ 52 | 🐛 0 | 🌐 Python | 📅 2026-10-27 - Prototype analysis tool that estimates the likelihood that a binary file contains compressed or encrypted bytes.
* [PackerID](https://github.com/sooshie/packerid) ⭐ 50 | 🐛 4 | 🌐 Python | 📅 2020-04-01 - Fork of packerid.py using PEid signatures and featuring additional output types, formats, digital signature extraction, and disassembly support.
* [AppSpear](https://github.com/UchihaL/AppSpear) ⭐ 46 | 🐛 1 | 🌐 C++ | 📅 2017-12-31 - Universal and automated unpacking system suitable for both Dalvik and ART.
* [PackerGrind](https://github.com/rewhy/adaptiveunpacker) ⭐ 38 | 🐛 0 | 🌐 C | 📅 2022-03-31 - Adaptive unpacking tool for tracking packing bahaviors and unpacking Android packed apps.
* [PyPackerDetect](https://github.com/cylance/PyPackerDetect) ⭐ 35 | 🐛 3 | 🌐 Python | 📅 2018-10-24 - Small Python script/library to detect whether an executable is packed.
* [PyPackerDetect (refactored)](https://github.com/packing-box/pypackerdetect) ⭐ 30 | 🐛 0 | 🌐 Python | 📅 2026-10-25 - A complete refactoring of the original project to a Python package with a console script to detect whether an executable is packed.
* [NotPacked++](https://github.com/packing-box/packer-masking-tool) ⭐ 24 | 🐛 1 | 🌐 C++ | 📅 2026-12-03 - Attack tool for altering packed samples so that they evade static packing detection.
* [PEiD (yara)](https://github.com/K-atc/PEiD) ⭐ 17 | 🐛 2 | 🌐 Go | 📅 2017-01-06 - Yet another implementation of PEiD with yara.
* [PolyUnpack](https://github.com/PlatonovIvan/PolyUnpack) ⭐ 13 | 🐛 1 | 🌐 C++ | 📅 2012-05-01 - Implemention attempt of the general approach for extracting the original hidden code of PE files without any heuristic assumptions.
* [XVolkolak](https://github.com/horsicq/XVolkolak) ⭐ 13 | 🐛 0 | 🌐 C++ | 📅 2027-01-01 - Qt/CMake emulator-unpacker project with a GUI and a console application.
* [PackID](https://github.com/mesaleh/PackiD) ⭐ 12 | 🐛 0 | 🌐 C++ | 📅 2016-03-06 - Packer identification multiplatform tool/library using the same database syntax as PEiD.
* [Oedipus](https://github.com/tum-i4/Oedipus) ⭐ 11 | 🐛 0 | 🌐 Python | 📅 2016-07-25 - A Python framework that uses machine learning algorithms to implement the metadata recovery attack against obfuscated programs.
* [OllyDbg Scripts](https://github.com/xshows/ollydbg-script) ⭐ 10 | 🐛 0 | 🌐 Batchfile | 📅 2018-04-27 - Collection of OllyDbg scripts for unpacking many different packers.
* [PyPeid](https://github.com/FFRI/pypeid) ⭐ 6 | 🐛 2 | 🌐 Python | 📅 2024-06-17 - Yet another implementation of PEiD with yara-python.
* [DSFF](https://github.com/packing-box/python-dsff) ⭐ 4 | 🐛 0 | 🌐 Python | 📅 2027-01-01 - DataSet File Format for exchanging datasets and converting to ARFF (for use with Weka), CSV or Packing-Box's dataset structure.
* [MalSearch](https://github.com/packing-box/python-malsearch) ⭐ 4 | 🐛 0 | 🌐 Python | 📅 2027-01-01 - Library for getting samples from multiple malware databases.
* [REMINDer](https://github.com/packing-box/reminder) ⭐ 4 | 🐛 0 | 🌐 Python | 📅 2026-10-30 - Implementation of the packing detection heuristic from the paper "Packed PE File Detection for Malware Forensics" of Han et al.
* [PANDI](https://github.com/dimitriwauters/PANDI) ⭐ 3 | 🐛 1 | 🌐 Jupyter Notebook | 📅 2024-01-03 - Dynamic packing detection solution built on top of PANDA.
* [Pefeats](https://github.com/roussieau/masterthesis/tree/master/src/detector/tools/pefeats) ⚠️ Archived - Utility for extracting 119 features from a PE file for use with machine learning algorithms.
* [ExePlot](https://github.com/packing-box/python-exeplot) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2026-12-26 - Library for plotting executable samples supporting multiple formats.
* [Pack-It-Easy!](https://github.com/packing-box/packbin) ⭐ 1 | 🐛 1 | 🌐 C | 📅 2026-12-01 - Custom extensible executable packer for experimenting with packing techniques.
* [BinStat](https://github.com/packing-box/binstat) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-02 - Python implementation of the packing detection heuristic from the paper "BinStat Tool for Recognition of Packed Executables".
* [aPLib](https://ibsensoftware.com/products_aPLib.html) - Compression library based on the algorithm used in aPACK.
* [Assiste (Packer)](https://web.archive.org/web/20211017145403/https://assiste.com/Packer.html) - Assiste.com's example list of packers.
* [BinUnpack](https://dl.acm.org/doi/10.1145/3243734.3243771?-) - Unpacking approach free from tedious memory access monitoring, therefore introducing very small runtime overhead.
* [Binutils](https://www.gnu.org/software/binutils) - The GNU Binutils are a collection of binary tools for Linux (it namely includes Readelf).
* [BitBlaze](http://bitblaze.cs.berkeley.edu/release/index.html) - Analysis platform that features a novel fusion of static and dynamic analysis techniques, mixed concrete and symbolic execution, and whole-system emulation and binary instrumentation, all to facilitate state-of-the art research on real security problems.
* [Capstone](https://www.capstone-engine.org) - Lightweight multi-platform, multi-architecture disassembly framework.
* [CFF Explorer](https://ntcore.com/?page_id=388) - PE32/64 and .NET editor, part of the Explorer Suite.
* [ChkEXE](https://defacto2.net/f/a91dea6?dosmachine=svga\&dosspeed=max) - Identifies almost any EXE/COM packer, crypter or protector.
* [Clamscan Unpacker](https://clamunpacker.sourceforge.io/) - Unpacker derived from ClamAV.
* [COM2EXE](https://defacto2.net/f/a520164?tool=com2exe) - Free tool for converting COM files to EXE format.
* [Defacto2 Analyzers Archive](https://defacto2.net/f/aa2e6ec) - Collection of 60 binary files analysers for MS-DOS and Windows32 from the 1990s and the 2000s.
* [Defacto2 Packers Archive](https://defacto2.net/f/a520164) - Collection of 460 binary and data file packers for MS-DOS and Windows32 from the 1990s and 2000s.
* [Defacto2 Unpackers Archive](https://defacto2.net/f/a218ab4) - Collection of 152 binary files unpackers for MS-DOS and Windows 32 from the 1990s and 2000s.
* [DynamoRIO](https://dynamorio.org) - Runtime code manipulation system that supports code transformations on any part of a program, while it executes.
* [Emulator](https://techdocs.broadcom.com/us/en/symantec-security-software/endpoint-security-and-management/endpoint-protection/all/Using-policies-to-manage-security/preventing-and-handling-virus-and-spyware-attacks-v40739565-d49e172/how-does-the-emulator-in-symantec-endpoint-protect-v121004909-d47e230.html) - Symantec Endpoint Protector (from v14) capability to create a virtual machine on the fly to identify, detonate, and eliminate malware hiding inside custom malware packers.
* [EtherUnpack](https://ether.gtisc.gatech.edu/web_unpack) - Precision universal automated unpacker (successor of PolyUnpack).
* [Eureka](https://web.archive.org/web/20150502154942/http://eureka.cyber-ta.org) - Binary static analysis preparation framework implementing a novel binary unpacking strategy based on statistical bigram analysis and coarse-grained execution tracing.
* [ExeScan](https://defacto2.net/f/ae2c42e) - Executable file analyzer which detects the most famous  EXE/COM Protectors, Packers, Converters and compilers.
* [EXETools](https://forum.exetools.com) - Forum for reverse engineering and executale packing related topics.
* [GetTyp](https://www.helger.com/gt/gt.htm) - File format detection program for DOS based on special strings and byte code.
* [GUnpacker](https://web.archive.org/web/20220121084407/http://qunpack.ahteam.org/?p=327) - Shell tool that performs OEP positioning and dumps decrypted code.
* [ImpREC](https://www.aldeid.com/wiki/ImpREC) - This can be used to repair the import table for packed programs.
* [Justin](https://doi.org/10.1007/978-3-540-87403-4_6) - Just-In-Time AV scanning ; generic unpacking solution.
* [Language 2000](https://farrokhi.net/language) - Ultimate compiler detection utility.
* [LordPE](https://www.aldeid.com/wiki/LordPE) - PE header viewer, editor and rebuilder.
* [MRC](https://mandiant-red-curtain.apponic.com) - (Mandiant Red Curtain) Free software for Incident Responders that assists with the analysis of malware ; it examines executable files (e.g., .exe, .dll, and so on) to determine how suspicious they are based on a set of criteria.
* [OEPdet](https://ieeexplore.ieee.org/abstract/document/7782073) - Automated original-entry-point detector.
* [OmniUnpack](https://doi.org/10.1109/ACSAC.2007.15) - New technique for fast, generic, and safe unpacking of malware by monitoring the execution in real-time and detecting the removed layers of packing.
* [PackerBreaker](https://web.archive.org/web/20150504162711/https://www.sysreveal.com/packerbreaker-intro) - Tool for helping unpack, decompress and decrypt most of the programs packed, compressed or encrypted using advanced emulation technology.
* [Packing Radar](https://packing-radar.com) - Web platform and REST API for checking whether an executable (PE, ELF or Mach-O) is packed and by which packer, combining the votes of multiple static detectors and machine learning models into a single verdict.
* [Pandora's Bochs](https://0x0badc0.de/gitweb?p=bochs/.git) - Extension to the Bochs PC eumlator to enable it to monitor execution of the unpacking stubs for extracting the original code.
* [PCjs](https://www.pcjs.org) - Uses JavaScript to recreate the IBM PC experience, using original ROMs, CPUs running at their original speeds, and early IBM video cards and monitors.
* [PE Compression Test](https://web.archive.org/web/20250427032942/http://pect.atspace.com) - List of packers tested on a few sample executables for comparing compressed sizes.
* [PE Detective](https://ntcore.com/?page_id=367) - This GUI tool can scan single PE files or entire directories (also recursevely) and generate complete reports.
* [PEdump](https://pedump.me/) - Dump windows PE files using Ruby.
* [PEiD](https://web.archive.org/web/20070529035022/https://www.secretashell.com/codomain/peid/) - Packed Executable iDentifier.
* [PEscan](https://tzworks.com/prototype_page.php?proto_id=15) - CLI tool to scan PE files to identify how they were constructed.
* [PEview](http://wjradburn.com/software) - Provides a quick and easy way to view the structure and content of 32-bit Portable Executable (PE) and Component Object File Format (COFF) files.
* [PExplorer](http://www.heaventools.com/overview.htm) - Most feature-packed program for inspecting the inner workings of your own software, and more importantly, third party Windows applications and libraries for which you do not have source code.
* [Pin](https://www.intel.com/content/www/us/en/developer/articles/tool/pin-a-dynamic-binary-instrumentation-tool.html) - Dynamic binary instrumentation framework for the IA-32, x86-64 and MIC instruction-set architectures that enables the creation of dynamic program analysis tools.
* [PROTECTiON iD](https://web.archive.org/web/20210331144912/https://protectionid.net) - PE file signature-based scanner.
* [ProTools](http://protools.narod.ru) - Programmer's Tools, a web site dedicated for all kinds of tools and utilities for the true WinBloze programmer, including packers, crypters, etc.
* [Quick Unpack](https://web.archive.org/web/20220119142245/http://qunpack.ahteam.org/?p=458) - Generic unpacker that facilitates the unpacking process.
* [RDG Packer Detector](https://web.archive.org/web/20220904151105/http://rdgsoft.net/) - Packer detection tool.
* [REMnux](https://remnux.org) - Linux toolkit for reverse-engineering and analyzing malicious software.
* [Renovo](https://dl.acm.org/doi/10.1145/1314389.1314399?tool) - Detection tool built on top of TEMU (dynamic analysis component of BitBlaze) based on the execution of newly-generated code and monitoring memory writes after the program starts.
* [ResourceHacker](http://angusj.com/resourcehacker) - Resource editor for 32bit and 64bit Windows applications.
* [RTD](https://www.sac.sk/download/pack/rtd_rp24.zip) - Rose Patch - TinyProt/Rosetiny Unpacker.
* [RUPP](https://www.sac.sk/download/pack/rupp037.rar) - ROSE SWE UnPaCKER PaCKaGE (for DOS executables only).
* [SAFE](mailto:mihai@cs.wisc.edu) - Static Analyzer For Executables (available on demand).
* [StudPE](http://www.cgsoftlabs.ro/studpe.html) - PE viewer and editor (32/64 bit).
* [SymPack](https://www.amazon.com/Norton-AntiVirus-2007-Old-Version/dp/B000IAOIXW) - Safe, portable, largely eﬀective but not generic library for packing detection and unpacking ; part of the Norton Antivirus solution.
* [Titanium Platform](https://www.reversinglabs.com/products/malware-analysis-platform) - Machine learning hybrid cloud platform that harvests thousands of file types at scale, speeds threat detection through machine learning binary analysis, and continuously monitors an index of over 10B files for future threats.
* [TrID](https://mark0.net/soft-trid-e.html) - Utility for identifying file types from their binary signatures.
* [Tuts 4 You](https://tuts4you.com) - Non-commercial, independent community dedicated to the sharing of knowledge and information on reverse code engineering.
* [UnpacMe](https://www.unpac.me) - Automated malware unpacking service.
* [Unpckarc](https://web.archive.org/web/20191218043307/http://www.woodmann.com/crackz/Tools/) - Packed executables detection tool relying on several heuristics.
* [UU](https://www.sac.sk/download/pack/uu215e.exe) - Universal Unpacker.
* [Uundo](https://www.sac.sk/download/pack/uundo.zip) - Universal Undo - Universal Unpacker.
* [Uunp (IDA Pro plugin)](https://www.hex-rays.com/blog/unpacking-mpressed-pe-dlls-with-the-bochs-plugin/) - IDA Pro debugger plug-in module automating the analysis and unpacking of packed binaries.
* [UUP](https://www.sac.sk/download/pack/uup14.zip) - Universal exe-file UnPacker.
* [VMUnpacker](https://web.archive.org/web/20241106123938/https://www.leechermods.com/2010/01/vmunpacker-16-latest-version.html) - Unpacker based on the technology of virtual machine.

<p align="center"><a href="#top"><img src="https://img.shields.io/badge/Back%20to%20top--lightgrey?style=social" alt="Back to top" height="20"/></a></p>

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2027-01-01._
