

all: syllabus.pdf Compile_Time_Polymorphism.pdf \
     Effective_C++.pdf Expressions_Statements_Functions.pdf \
     Intro_To_C++.pdf Object_Life_Cycle.pdf \
     Reference_Types.pdf Runtime_Polymorphism.pdf \
     Smart_Pointers.pdf Types.pdf gtkmm.pdf



#.SUFFIXES: .typ .pdf

%.pdf: %.typst
	typst compile $< $@


clean: 
	rm -f *.pdf

