# Promote user to be a superuser

To promote a normal user to be a super user you can use the following command. Replace <<username>> with the username that you want to promote

```
php app/console scorecard:promote-superuser <<username>>
```

# Import metrics definitions

# Reset scorecard

Reset scorecard. This will delete all users, issues, projects, ... so be careful!

```
php app/console scorecard:reset
```