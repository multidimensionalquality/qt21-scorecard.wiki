# Promote user to be a superuser

To promote a normal user to be a super user you can use the following command. Replace <<username>> with the username that you want to promote

```
php app/console scorecard:promote-superuser <<username>>
```

# Import issue definitions

Scorecard contains a tool to import issue definitions to the database. It requires the issue definitions to be defined as a .php file. Here is a sample file that defines two issues to show the file format:

```
$issuenames['accuracy'] = "Accuracy";
$definitions['accuracy'] = "The target text does not accurately reflect the source text, allowing for any differences authorized by specifications.";
$mqmCore['accuracy'] = "no";
$automatable['accuracy'] = "no";
$parent['accuracy'] = "";
$children['accuracy'] = "mistranslation|omission|untranslated|addition"; 
$appliesTo['accuracy'] = "target";
$examples['accuracy'] = "";
$notes['accuracy'] = "<li>Most cases of //accuracy// are addressed by one of the more specific subtypes listed below.</li><li>In Machine Translation literature, this category is typically referred to as "Adequacy".</li>";

$issuenames['addition'] = "Addition";
$definitions['addition'] = "The target text includes text not present in the source.";
$mqmCore['addition'] = "yes";
$automatable['addition'] = "yes";
$parent['addition'] = "accuracy";
$children['addition'] = ""; 
$appliesTo['addition'] = "target";
$examples['addition'] = "<li>A translation includes portions of another translation that were inadvertently pasted into the document.</li>";
$notes['addition'] = "";
```

To import this file in the `Issue` mysql database table use this command:

```
php app\console scorecard:import:issues <<path to .php file>>
```

Warning: The import will reset the database. It will delete all projects and users.

# Reset scorecard

Reset scorecard. This will delete all users, issues, projects, ... so be careful!

```
php app/console scorecard:reset
```