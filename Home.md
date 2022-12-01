This is a curated list of programming talks, mainly so I don't have to forward the same email again and again.

They are not the best talks in 20xx (or ever), nor will they supercharge your career, just stuff I found useful and/or interesting.

---

(these were part of my original email)

[Transforming Code into Beautiful, Idiomatic Python](https://www.youtube.com/watch?v=OSGv2VnC0go) by Raymond Hettinger. Start with this one.

[Beyond PEP 8 -- Best practices for beautiful intelligible code](https://www.youtube.com/watch?v=wf-BqAjZb8M) by Raymond Hettinger. Follow up with this one.

[Python's Class Development Toolkit](https://www.youtube.com/watch?v=HTLu2DFOdTg) by Raymond Hettinger. Python OOP done right.

[Super considered super!](https://www.youtube.com/watch?v=EiOglTERPEo) by Raymond Hettinger. Goes deeper into Python inheritance; great, but leave it for later.

[API design: Lessons Learned](https://www.youtube.com/watch?v=heJuQWNdwJI) by Raymond Hettinger.

[The Clean Architecture in Python](https://youtu.be/DJtef410XaM) by Brandon Rhodes.

[You look at it till a solution occurs](https://youtu.be/S0CU0VqcYhI) by Brandon Rhodes.

[Programming is terrible: Lessons learned from a life wasted](https://youtu.be/_eVcYAIzJfA) by Thomas Edward Figg.

[Boundaries](https://www.youtube.com/watch?v=eOYal8elnZk) by Gary Bernhardt.

[What Does It Take To Be An Expert At Python?](https://www.youtube.com/watch?v=7lmCu8wz8ro) by James Powell.

---

[Fast Test, Slow Test](https://www.youtube.com/watch?v=RAxiiRPHS9k) by Gary Bernhardt.

TODO: [Units Need Testing Too](https://pyvideo.org/pycon-us-2011/pycon-2011--units-need-testing-too.html)  by Gary Bernhardt.

TODO: David Beazley stuff.

* http://www.dabeaz.com/generators/

TODO: [The Art of Subclassing](https://www.youtube.com/watch?v=miGolgp9xq8) by Raymond Hettinger.

---

[Writing Software](https://www.youtube.com/watch?v=9LfmrkyP81M) by David Heinemeier Hansson.

* TDD/patterns/etc. have become a diet; people are defensive because they're invested in it. They are treated the first priority when working code and clarity should be; often, using them as the first thing to inform design makes the design worse, not better.
* Programming is most of the time less like engineering / science and more like writing/art. You have to develop an eye by reading and writing a lot; it can't really be helped by just dropping in practices and patterns.
* Code is just a draft, rewriting encouraged.

---

[Engineering for the Long Game](https://www.youtube.com/watch?v=p0jGmgIrf_M) by Astrid Atkinson.

---

[Preventing the Collapse of Civilization](https://www.youtube.com/watch?v=pW-SOdj4Kkk) by Jonathan Blow.

* [1177 BC: The Year Civilization Collapsed](https://www.youtube.com/watch?v=bRcu-ysocX4) by Eric Cline.

---

[What We Can Learn From Software History](https://www.hillelwayne.com/talks/software-history/) by Hillel Wayne.

* People like narratives, even if they're not true.
* He uses reversing a linked list interview question as an example, and finds (on Usenet archives, mostly) it was actually related to people knowing C in the 1980s, not "knowing CS", and "not thinking fast"; the change to the latter happened gradually as people moved to different contexts, forgot about the original reason, and created various post-hoc rationalizations; the most popular were cemented by various influential articles/books in the 2000s (Joel Spolsky, Cracking the Coding Interview).
* SOLID is given as as similar example in the beginning of the talk.
* The conclusion is that you too can research and answer your own questions about stuff, and that you should.

[Intro to Empirical Software Engineering: What We Know We Don't Know](https://www.hillelwayne.com/talks/what-we-know-we-dont-know/) by Hillel Wayne.

* Most everything in software is a belief. Logic is often flawed. In most cases, we don' know.
* Empirical engineering can help.
* There are some studies/papers, but not enough (for now).
  * It's a young field.
  * There are lots of inter-related factors, and it's hard to distinguish correlation from causation.
  * One paper is not trustworthy. We need results to be replicated.
* Some things that *don't work*:
  * Long variable names vs. abbreviated ones: Time for debugging remains the same; long names made it easier to anchor and navigate code, short ones made people read more carefully.
  * Code smells: Code smells are associated with bugs, but fixing the smells did not fix the bugs; parts of the code that are difficult create both smells and bugs.
  * Programming language: Famous code mining study about how many bugs by language overturned by mistake on how commits were classified; after factoring that in, all the differences in language went away.
    * It may still matter, but we don't know.
* Software engineering is complicated, and a young field. We don't know the answers.
  * But nobody else does either. There are people saying *you must do X*, but they don't know, they're just saying that, they just believe it.
  * We as an industry are affected by "**charisma-driven-development**".
  * "We don't actually know anything, nobody does. And that means **anybody who is certain about what is or isn't true about software is probably wrong**, and probably trying to sell you something." [emphasis mine]
  
* Some things that **do work**:
  * For finding defects:
    * **Lines of code**: more LOC, more bugs.
    * **Organizational structure**: more cross-cutting (business) concerns, more bugs; more people touching the code, more bugs; more groups touching the code, more bugs.
    * **Simple testing**, e.g. in distributed systems, 9/10 of crashes are caused by unhandled exceptions or config errors.
    * **More/better requirements/design**: half of the worst bugs that are the hardest to fix are requirement or design issues.
  * For preventing defects:
    * This is harder; lots of things we think help, but don't, not measurably; e.g. TDD does not work measurably better than non-TDD testing.
    * **Code review** *works*
      * (provided they're small enough and done for shorter amounts of time)
      * finds 60-80% of all the bugs
      * about only 1/4 of the comment that block are about functionality, the rest are code quality
    * Stuff that is general to knowledge workers (way more studies available)
      * **Sleep deprivation** (lower is better)
      * **Stress levels** (lower is better)
      * **Hours worked** (lower is better)
* Some books:
  * [Making Software](https://www.goodreads.com/book/show/8553359-making-software)
  * [The Leprechauns of Software Engineering](https://www.goodreads.com/book/show/15874425-the-leprechauns-of-software-engineering); while skeptical of the idea of empirical engineering, good for learning the methodology of evaluating research

---

[The Mental Game of Python](https://www.youtube.com/watch?v=UANN2Eu6ZnM) by Raymond Hettinger

* not about programming, about problem solving strategies

chunking and aliasing

* (psych concepts)
* example: the random module
  * instead of repeating code to get a random int in a range, write a function: transform a thing that takes n pieces of your mind to one that takes 1 (chunking)
  * it works in the same way as range, so call it randrange: transform a thing you don't know into one you already do (aliasing)
    * my note: that's why APIs should be symmetrical when possible
* chunking: "it is the core of our craft; it's what we're here to do"
* programming explained to children: "the computer gives us words that do things; what daddy does is make computers easier to use [by making new words]"

solve a related but simpler problem + incremental development

* the feynman method of solving probems: write down a clear problem spec; think very very hard; write down a solution
* problem: find the path to target in json
  * simpler problem: count occurences of target in node (list)
    * simpler problem: check if the target *is* the node
    * another simpler problem: check if the target is in a list node (via recursion)
      * nested lists still work! (because recursion)
    * another simpler problem: check if the target is a value in a dict node
  * back to the main problem: the same flow as before, just return paths instead of counts
* methodology that scales really well to large problems

build classed independently and let inheritance discover itself

* a lot of real life problems aren't tic tac toe problems, whre you can see to the end; they are chess problems, where you can't
* problem: build a collections of data validation utilities using descriptors
* shows how to move stuff into base classes, both for sharing a common method (behavior), and for extending a common method (behavior)

* repeat 2x before refactoring for reuse; teaches you what the commonalities are
  * my note: ties in to the Tef article

repeat tasks manually until patterns emegre, then move to a function. continue to generalize as needed.

* problem: convert csv to xml 
* repeat (copy-paste) enough to let the pattern establish itself
* small changes when refactoring (moving code to functions), check the output is the same, repeat
* the add_element() function was discovered, not planned; works the same for default values
* generalize, use until you bump into a case where it doesn't generalize anymore, generalize again
* "I can't count the number of people who make their life worse by the first word they type is def; if the first word they type is def, then the only way to see what's going on inside is with print statements or a debugger or breakpoint() [...]"
* fully factored code reads like english

consider object oriented programming as a graph traversal problem

* example: kaprekar function
* ... traverse between existing tools (stdlib and pypi)
* you need to have the object model in your head
  * my note: and/or be able to explore new object models

---

[Object Oriented Programming from scratch (four times)](https://www.youtube.com/watch?v=8moWQ1561FY) by Raymond Hettinger

(seen, didn't take notes)

---


[Preventing, Finding, and Fixing Bugs On a Time Budget](https://www.youtube.com/watch?v=ARKbfWk4Xyw) by Raymond Hettinger

[slides](https://pybay.com/site_media/slides/raymond2018-keynote/coverage.html)

* threat modeling applied to testing: what is your error tolerance? what kind of errors do you expect to get?
* covers testing tools; he likes them because he uses them; they have downsides

doctest

* quick to write (almost free)
* helps you validate as you write along
* reminds you how to use your own stuff
  * sometime you're not familiar with the thing you're implementing (e.g. some algo): **just because you wrote it, it doesn't mean you understand it**
* can use sphinx to make it into nice docs
* **persuasive programming**: when you read the code, it convinces you that it's correct
* caveat: only good for docs, not unit testing
  
pytest

* much less typing than unittest
  * nearly zero overhead, especially for pure function stuff
  * for his example, unittest was 60% more verbose
* this is important
  * Kent Beck: (paraphrasing) "I don't get paid to write tests, I get to write working code"
    * corolary: **if you can write tests faster, you can test more in the same amount of time**

coverage

* his example has 100% coverage
* caveat: 100% test coverage means very little: all the lines ran (correctly? incorrectly? no one knows); you can still have bugs
      
static typing

* if you only use the typing module (no checking), you get clearer code, better tooltips, better docs
  * also, **people who think in terms of type signatures tend to write cleaner APIs**
* add mypy for checking
* caveat: wrestling the type system can be time consuming (e.g. for  covariant/contravariant things)
  * my note: **know when to quit**
* caveat: in some environments, type errors are not that common (but in some they are; threat modeling!)
* caveat: there's a disconnect between human language and type system language (e.g. a human sees a matrix, mypy wants an Iterable[Iterable[...]]; that's confusing)
* caveat: silently ignores some stuff (my note: use --strict)
  
pyflakes

* cheap to run
* unlike pylint, it's not very opinionated, and mostly finds actual bugs
  
hypothesis

* what it is
  * you're not making a test case, just saying there's some relationship between the inputs and the outputs
  * has a strategy for geneating inputs
  * if it finds one that fails, it tries to give you a simple version
* cheap to use, finds real bugs the others don't
  
questions

* lots of tests ossify your code, and when you change code you also have to change tests; is that a problem in practice?
  * yes!
  * one solution: unit tests; changing things only breaks tests for the units that were touched
  * it's common that 100% coverage weighs you down; Kent Beck: "test the things that matter"
  * some say it is a fact of life
* how will testing in stdlib evolve in the future? (note, this is from 2018)
  * stuck with unittest because no external libs requirement
  * ossification doesn't affect stdlib, because it's *standard* (ossified by design)
  * he uses hypothesis while developing, adding the found failing cases back into the code
  * there's no requirement for 100% coverage
    * they do lots of error checking for stuff that is hard to trigger (e.g. memory allocation issues); it's hard to get that fully covered

