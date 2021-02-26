**As the app is used today by some users, the slipbox is in danger of becoming**
* a collection of unrelated thoughts
* unusable and overly complex 
* reliant on memory

I come to these conclusions because users of the app are reporting to me the following.
* Desires for categories
* They feel overwhelmed when using the app. 
* Some feel like they don't learn in a day or have complex enough thoughts to write down.

If a user is desiring categories they most likely aren't taking advantage of the app's organization system in a smart way. The app is not prescriptive to **how** users should put information into it. If a user is feeling overwhelmed by the app, this could be for any number of reasons. I think prescribing ways of adding information would address some cases. Carefully crafting a user experience can give **focus** to the tasks that need them and abstract away the unnecessary ones. In the case of users not feeling like they're learning, I think this could be an opportunity for **coaching.** I think the app could also be more prescriptive in describing how users could act outside of the apps ecosystem in the name of furthering their own interests and setting them up for success on their own intellectual endeavors.

# Prescriptive User Activity Planning

## Implemented

### CREATE MODE
1. Write the note
    * Their focus and only objective should be solely on writing a clear and concise note with one idea.
2. Find connections
    * Their focus and only objective should be to further existing arguments/questions they want to answer.
    * To do this, users should have to start at a screen where they have to select an index question they've asked. After they select a question, they should be able to easily go through their notes and
      * Add a link
      * Create a "bridge" note in the case that they can't make a direct link but need a concept in between the note they want to link to
3. Is this the entry point to a new discussion?
    * If yes, have user write a new question/discussion
    * If no move on to source
4. Add a source
    * This one is straightforward, just add a source from an existing list.
    * If they input a new source, they should be able to indicate if they want to create an accompanying literature note (source)

* Create mode for questions?
* Create mode for sources?

## POSSIBILITIES TO IMPELEMENT

### DISCOVERY MODE
* Discover new arguments

* Orphan notes (not attached to a question)
  * Need a better word for orphan

* Way of going back through the create link flow from discovery mode, not just for orphaned notes but we'll have to treat them differently because there may be existing connections that the current flow can't account for.
  * In what situations would a user want to do this?

* Way of editing an existing item - full screen mode?
  * In what situations would a user want to do this? 

* Users find a lot of value from visualizing their entire slipbox? I think this is valuable to in terms of seeing patterns potentially but I can't say exactly what it could be valuable for. I do know that the force directed graph is probably the wrong way to visualize this information. Additionally, I think putting too much detail there could be a bad approach if the goal is to see macro level patterns. This could be the direction that the BRAIN tab goes
  * Examples of different visualizations to think about how they could apply or be more useful
    * https://observablehq.com/@d3/arc-diagram
    * https://observablehq.com/@d3/hierarchical-edge-bundling
    * https://observablehq.com/@mbostock/tree-of-life
    * https://observablehq.com/@d3/circle-packing
  * The brain could be used to observe structural similarities and differences between index questions/topics to cut down on the overall level of data being displayed and make a more useful and engaging tool/visualization

* There should be a way of viewing questions outside of create mode. I think users would want to do the following actions while there.
  * Update the "current understanding" of a question
    * Should there be a "current understanding" section of a question? Obviously it will change over time but this could be used as a temporary topic summary of an index question.

### EXPORT MODE
* Rough draft/projects

  * I think I would like to be able to import "questions" into a project for the purpose of eventually exporting a linear argument/rough draft
    * Does it make sense to have slipbox make sensible defaults when it comes to a first attempt at a linear order and then allow the user to change the order of the notes, remove notes, etc..
    * Then the user could download a file with the notes as plain text or in some kind of document with the notes in the specified user order with links to the sources used that are downloaded in a separate document?
    * Do these projects have to be persisted in the slipbox?
    * It feels like scope creep for the user to do their actual rough draft in the app, at least for now that's way beyond an MVP feature. 
    * Being able to make comments and notes in places in the project could be really useful to capture insight or what you're thinking at the time when you're making the order. Perhaps this is also beyond an MVP feature.
    * What is the minimum possible functionality a project would need to export linear set of notes for the purpose of creating a rough draft on the project?

* Collaboration
  * I think it would only be possible to have a nice experience that wasn't sending text files around to collaborate if there was a server involved.

  * What if we had a server that didn't have authentication. Anything posted to it would be public. No moderation on it either. It's only purpose would be to allow people to post critical masses of notes along with a rough draft. People would do this to have an easily shareable thing that they could just link people to and then people could go there and comment directly on it.
    * This could also directly link any sources involved. 
      * Does source metadata have to change to accommodate this? Do we need a URL optional piece?
    * I think having a random hash or uuid on the url would be elegant. Something like the following where the user is given the url to go to after posting.
      * shareslipbox.com/<uuid>
    * How would I handle content moderation? Would I even need to? 
    * What are the security vulnerabilities with this?
      * Would it help if you could only POST to there from one domain?


## User Coaching
Users could benefit from adopting different habits and working inside of a framework.
* Growth mindset - This is the only way to make big intellectual endeavors sustainable. If you're having fun while learning and your joy propels you forward you'll be able to accomplish a lot more and enjoy more of the moment. Every note written and every connection made is a win and helps propel future project and endeavors
* Read with a pen
* Let your interests guide you
* Make "research" more accessible - It's really just writing down shit that interests you. Worry about if it 
* "write notes in a way that if you completely forgot ever writing the note or where it came from, you could read it again and immediately understand what the note was about"
  * The point of this app is that you don't need to memorize, you don't have to keep everything in your head. Focus on the difficult task of concisely writing thoughts down.
* "this is a bottom up approach. follow your interests. all this app asks you to do is write down what you learn in a day and at the end of the day put it inside of the app in a smart way.

## Life coaching
* Would people pay for individualized coaching?
* How do I give feedback to users on how to act outside of the app? 
  * Growth mindset, read w/ a pen, let your interests guide you