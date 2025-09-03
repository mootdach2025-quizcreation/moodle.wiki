# Project scope

## In scope

* Add question to quiz.
* Only multiple-choice, single answer questions. Shuffle always on.
* Edit question text, edit choice text, add new choice.
* Single page quiz.
* Just plain text.

## Out of scope - until later

* Keyboard focus handling
* HTML editor.
* Images/files in content.
* Other options for multi-choice questions.
* Other question types.
* Random questions.
* Multi-page quizzes.
* Quiz secitons.
* Other quiz setup options.
* Any attempt to get this integrated into Moodle core.
* Use proper save functions for questions
* validation of question edits

## Code structure

* In `mod_quiz`
  * New script `simpleedit.php` (initially copied from edit.php)
  * Related JavaScript to make it work
  * Behat tests
* In `core_question`
  * New service to add question
  * New service to update a question when part is changed
* In `qtype_multichoice` (some of this should be generalised and moved to `core_question`)
  * Template & renderable to render the editable view
  * JavaScript to make the editing work
  * tests script to use during development
  * Behat tests



