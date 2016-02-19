
Possible error in how empty is used in TemplateEditorProcess

http://kunststube.net/isset/



***

####19/02/2016 - Fixing sequence dependency

**Issue**: Student needs to finish AND pass a quiz before they can attempt the next
quiz in the sequence. At the moment, finishing a quiz with a zero score will allow
then to move on.

The URL that lists available quizzes is ``/public/index/available``,
so from ``available.phtml``, we have:
```php
if ($vQuiz->hasPendingPrerequisite($this->username)){
  $vQuizStatus = Model_Quiz_Quiz::PREREQUISITE_PENDING;
  echo "\t\t<td>Prerequisite pending</td>\n";
}
...
if ($vQuizStatus == Model_Quiz_Quiz::PREREQUISITE_PENDING){
  echo "\t\t<td class='pending'>N/A</td>\n";
}
```
Note that ``$vQuiz`` is just an element of the array ``$vAvailable`` constructed
by the function ``availableAction()`` in ``IndexController.php``.
Here is part of the code that populates the array:
```php
		$vQuizzes = Model_Quiz_Quiz::getAll(true);
    ...
    foreach($vQuizzes as $vQuiz){
			if($this->view->is_admin)
				$vAvailable[] = $vQuiz;
      else if( ... ) // user belongs to the right group
    		$vAvailable[] = $vQuiz;
	}
}
```
The above code does not deal with prerequisites at all, so it seems safe to assume that prerequisites are implemented in the following function in ``Quiz.php``:
```php
function hasPendingPrerequisite($username){
  // get the quiz id of the prerequisite
  $prereq = $this->getPrerequisite();
  if(!$prereq)
    return false;

  // check if there has been an attempt before
  $attempt = Model_Quiz_QuizAttempt::fromQuizAndUser($prereq, $username);
  if(!$attempt)
    return true;
  if($attempt->getDate_finished()){
    return false;
  }
  return true;
```
You can see that the above code only checks if an attempt on the quiz
exists (by calling ``getDate_finished()``).
There is actually another section in ``available.phtml``, and this is for the column 'Status' where you can see either pass or fail. How PASS or FAIL is determined is by this boolean check:
```php
$vHighest = Model_Quiz_QuizAttempt::getHighestMarkQuiz($this->username, $vQuiz);
if (($vHighest->getTotal_score()/$vQuiz->getTotalQuestions())*100 >= $vQuiz->getPercentage_pass()){...}
```
Therefore there is already a function ``getHighestMarkQuiz()`` that
gives you the best QuizAttempt, and then you can test pass or fail
from this highest score.

My solution was to leverage the ``getHighestMarkQuiz()`` function,
by adding ``hasPassedQuiz()`` method in QuizAttempt class:
```php
public function hasPassedQuiz(){
  // if quiz was never finished, then it was never passed.
  // otherwise check if best score is a passing score
  if (isset($this->date_finished)){
    $pass_score = $this->getQuiz()->getPercentage_pass();
    $best_score = 100 * $this->getTotal_score() / $this->getQuiz()->getTotalQuestions();
    if ($best_score >= $pass_score)
      return true;
  }
  return false;
}
```
So going back to ``Quiz.php``, we have
```php
function hasPendingPrerequisite($username){

  // get the prerequisite question, if it exists
  $prereq = $this->getPrerequisite();
  if(!$prereq)
    return false;
  $prereq_question = Model_Quiz_Quiz::fromID($prereq);

  // get the best attempt on this question, if it exists
  $attempt = Model_Quiz_QuizAttempt::getHighestMarkQuiz($username,$prereq_question);

  if(!$attempt){
    return true;
  }
  // if quiz has been attempted and passed, then there is no pending prerequisite
  if($attempt->getDate_finished() && $attempt-> hasPassedQuiz()){
    return false;
  }
  return true;
}
```
and to be consistent, I also modified the if statement in
``available.phtml`` to
```php
if($vHighest->hasPassedQuiz()){...}
```
