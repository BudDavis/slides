

all: cse1326_01.pdf cse1326_02.pdf syllabus.pdf


#.SUFFIXES: .typ .pdf

%.pdf: %.typst
	typst compile $< $@


clean:
	rm -f *.pdf

