# InboxIQ --- AI Collaboration Log

**Competition:** 2026 AI Vibe Coding Competition\
**Project:** Individual project\
**AI tool used:** ChatGPT

## Official competition attribution

2026 AI Vibe Coding 大赛\
主办单位｜香港中文大学（深圳）人文社科学院跨文化交流学科部

2026 AI Vibe Coding Competition\
Presented by the Division of Intercultural Communication\
School of Humanities and Social Science\
The Chinese University of Hong Kong, Shenzhen

## Purpose of this log

This log records the development and improvement of InboxIQ through
natural-language collaboration with ChatGPT. Key prompt descriptions are
paraphrased for clarity rather than reproduced word for word. I provided
the project idea, requirements, feedback and design decisions. ChatGPT
assisted with prototyping, revising the interface, debugging and
implementing the changes I requested. I made the final decisions about
the direction and scope of the project.

## Round 1 --- Developing and evaluating my idea

**Problem identified by me**

I noticed that university students can receive a large volume of
school-related emails. Important announcements and opportunities may be
overlooked when they are mixed with routine or less relevant messages. I
wanted to address the difficulty of managing a crowded student inbox.

**Key prompt / request summary**

I shared my idea for a university student email organiser with ChatGPT
and asked it to evaluate the idea honestly and critically, including its
weaknesses and suitability for the competition. I also asked for help
developing the concept and identifying the requirements that needed to
be clarified before building a prototype.

**AI contribution**

ChatGPT helped me assess the idea, challenge assumptions and consider
how the concept could be developed into a practical project. It helped
me think through possible features and the user experience.

**My decisions and contribution**

I decided to develop InboxIQ and defined its target audience and the
core problem it would address. I outlined the features I wanted in the
prototype, explained how they should work and determined how the
platform should be structured. I made the key product decision that
students should be able to read the complete original email rather than
rely on an AI-generated summary that might omit or misrepresent
important information.

**Outcome**

I established InboxIQ as a student-focused email organiser designed to
help students identify important university communications and
opportunities relevant to their interests.

## Round 2 --- Building and refining the prototype

**Problems and requirements identified by me**

As I reviewed the early prototypes, I identified several areas that
needed improvement:

-   Email details were difficult to see because the full message
    appeared too far below the email header or list.
-   Some categories overlapped in meaning and created unnecessary
    complexity.
-   I preferred having a student profile and dashboard visible in the
    sidebar.
-   Deadlines and unopened-email status needed to be easier to notice.
-   I wanted the prototype to demonstrate interactions beyond simply
    organising emails.

**Key prompt / request summary**

I asked ChatGPT to revise the interface so that the full email body
would appear directly below the selected email header, simplify
overlapping categories, retain the side profile and dashboard, and make
important information and read status clearer. 

**AI contribution**

ChatGPT assisted with generating and revising the prototype's HTML, CSS
and JavaScript, debugging issues, refining the interface and
implementing the requested interactions.

**My decisions and contribution**

I decided which features and categories to keep, rejected unnecessary
subcategories and prioritised showing the original email content instead
of replacing it with a summary. I decided that composing a message and
viewing it in Sent should be demonstrated. I also kept the project as a
sample-based prototype rather than claiming that it was connected to a
real university mailbox.

**Outcome**

The prototype developed into an interactive email organiser with deadline visibility, categorized based on student's interest, read status, email composition and a simulated Sent folder.

## Round 3 --- Gathering feedback, evaluating suggestions and making improvements

**Feedback gathered by me**

After preparing the prototype, I asked three students to test it using
practical tasks and share feedback about its usability, organisation and
features. The tasks included finding a relevant opportunity, identifying
a mandatory university notice and its deadline, finding and opening an
unread email, locating a professor's reply, composing an email and
finding it in Sent, and exploring the inbox.

I reviewed their comments and considered which suggestions would
genuinely improve the product and fit its intended scope.

**Key prompt / request summary**

I shared the participants' feedback with ChatGPT and asked for help
reviewing and organising it. I used the discussion to identify possible
improvements, while making my own decisions about which suggestions to
adopt, which to reject and how to refine the prototype.

**Main feedback and my evaluation**

-   **For You and Edit Interests:** Participants found the
    interest-based section useful. One participant considered Edit
    Interests the best feature, while another suggested adding an
    "Others" option so students could select interests beyond the
    existing choices. I decided to retain personalised interests and
    provide more flexibility for students to express them.
-   **Deadlines and important information:** Participants found the
    deadline feature particularly helpful. I decided to retain it
    because it helps students identify time-sensitive information
    without having to search through the entire email. I also kept
    deadline information tied to what is actually stated in the original
    message.
-   **Unread-email visibility:** Feedback was mixed. One participant
    found the unread indicator difficult to notice and suggested using
    more colour, while another found it easy to understand. A third
    suggested placing unread emails above read emails. I decided to make
    unread status clearer and introduce unread-first sorting.
-   **University Essentials and School Essentials:** A participant
    suggested distinguishing university-wide administrative notices from
    school, professor and course-related announcements. I agreed that
    these serve different purposes and decided to organise them as
    separate subsections under University Essentials.
-   **Personal correspondence:** A participant suggested renaming
    Personal to Responses or Replies. I considered the suggestion but
    decided to keep Personal because the section covers one-to-one
    correspondence more broadly, not only replies to messages sent by
    the student.
-   **Sent emails and Drafts:** Participants suggested that sent
    messages should not be mixed with received emails and that a Drafts
    section would be useful. I decided to keep Sent separate from the
    received inbox and include Drafts.
-   **Starred and Trash:** Participants suggested adding a Star feature
    for important emails and a Trash section. I considered both useful,
    familiar email-management functions and decided to include them.
-   **Composing messages, Sent and repeatable testing:** The feedback
    and testing process highlighted the value of demonstrating the
    ability to compose a message and find it in Sent. I decided to
    retain these interactions and ensure composed messages appear in the
    demo Sent folder. 
-   **General category:** Participants suggested removing General
    because it added another category without providing enough value.
    One participant also suggested that interests not selected under For
    You could appear under General. After considering the overall
    feedback, I decided not to retain General as a prominent section.
    Unmatched emails remain accessible in the Inbox instead.
-   **Unread email counts:** Participants suggested showing the number
    of unread emails rather than the total number of emails beside
    sections. I agreed because unread counts provide more useful
    information about what still needs attention.
-   **Feature guidance:** I decided to make an introductory guide to
    help new users understand the main functions.
-   **More control over email order:** One participant suggested having
    more control over the order of emails. I considered the suggestion
    but decided not to add extra manual reordering options, in order to
    keep the interface focused and avoid unnecessary complexity.

**AI contribution**

ChatGPT helped me organise the feedback, consider possible responses and
implement the specific changes I selected. It supported the process, but
the final decisions about which feedback to keep and which changes to
make were mine.

**My decisions and contribution**

I noted down important feedbacks from each participant and evaluated suggestions based on InboxIQ's purpose and usability rather than implementing every suggestion automatically. I selected the features and changes that I considered useful, including interest editing, starring, Trash, Drafts, composing messages and a separate Sent folder. I specified that composed messages should appear in Sent. 

**Outcome**

The prototype was revised based on the first round of student testing.
The changes aimed to make important emails easier to find, improve
familiar email-management functions and reduce unnecessary categories.

## Round 4 --- Second round of testing and further refinement

**Feedback gathered by me**

After making the first set of improvements, I asked the same three
students to test the revised prototype again. Their feedback focused on
the unread-email reading experience, section counts and visual clarity.

A key issue was that unread-first sorting moved an email down the list
immediately after it was opened. This interrupted the reading experience
and made users lose their place. 

**Key prompt / request summary**

I shared the second round of feedback with ChatGPT and asked it to
refine the prototype. I specifically requested that an email remain in
its current position while being read, that unread counts represent
unread messages in each relevant section, and that unnecessary
decorative icons be removed.

**AI contribution**

ChatGPT helped revise the email-ordering behaviour, update the unread
counts and simplify the visual presentation. It also assisted with
implementing the final sidebar structure I specified.

**Changes made with AI**

-   Modified unread-first sorting so opening an email does not
    immediately move it down the list.
-   Kept the opened email in its current position while the user reads
    it; the ordering is recalculated after the user navigates to another
    section or changes the view.
-   Changed sidebar counts to represent unread emails within each
    relevant section.
-   Removed unnecessary decorative icons to make navigation cleaner.
-   Combined Inbox and All Emails into one Inbox because they
    represented the same collection of received messages.
-   Organised University-wide and School Essentials underneath a
    collapsible University Essentials section, keeping the two types of
    communication distinguishable while reducing sidebar clutter.
-   Removed the additional explanatory block in the email detail view
    because I did not find its suggested next steps and extra
    explanations useful.

**My decisions and contribution**

I reviewed the second round of feedback and prioritised changes that
reduced confusion rather than simply adding more functionality. I agreed
that an email should not move while someone is reading it, even if
opening it changes its read status. I also decided that Inbox and All
Emails were duplicates and should be combined. I retained
University-wide and School Essentials as separate subsections because
they represent different types of communication, but placed them under
one collapsible parent section. 

**Outcome**

The second round of testing led to further improvements in the reading
experience, unread counts and sidebar organisation. The prototype was
made more consistent and less cluttered while retaining the features
that students found useful.

## Summary of roles

### My contribution

-   Identified the problem and proposed the InboxIQ idea.
-   Defined the target users, product requirements and intended
    features.
-   Explained how I wanted the prototype to work and made the key design
    decisions.
-   Reviewed the prototypes and provided detailed revision instructions.
-   Asked three students to test the prototype and gathered their
    feedback across two rounds.
-   Evaluated the feedback and decided which suggestions to implement or
    decline.
-   Determined the final scope, user experience and improvements.

### ChatGPT's contribution

-   Critically evaluated the idea I proposed.
-   Assisted with generating and revising the prototype code.
-   Helped debug and refine the interface and interactions.
-   Helped organise participant feedback and implement the changes I
    selected.

## Transparency and prototype limitations

The current InboxIQ prototype is a standalone demonstration using
fictional or anonymised sample email content. It is not connected to
Outlook or a university mailbox, does not retrieve live emails, and does
not perform live AI classification or mailbox synchronisation. Messages
composed in the demo are not delivered; email composition and management
functions are simulated.

The prototype was designed with CUHK-SZ's university email environment
in mind. Its sample emails are based on realistic types of university
communications, and its categories and features demonstrate how students
could organise their actual university emails.

If developed into a fully functional application, InboxIQ would connect
to Outlook with appropriate user authorisation and privacy protections,
retrieve students' emails and apply the demonstrated organisation
features to their actual inboxes. 

InboxIQ is an independent student-developed demonstration project. It is
not an official CUHK-Shenzhen email service and does not claim to
represent or be endorsed by the University.
