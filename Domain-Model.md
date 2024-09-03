## Iteration 1 and 2 Domain Model

The following domain model represents many to one relationship that Choice is a response to Question class.

<img width="716" alt="kupolls-iteration1-domain-model" src="https://github.com/user-attachments/assets/825208f5-28ce-4dde-86ae-a7c6b68f7059">

## Iteration 3 Domain Model

Vote and User classes are introduced to illustrated that many votes are for one choice and many votes are made by a user.

<img width="1015" alt="Screenshot 2567-09-03 at 14 13 51" src="https://github.com/user-attachments/assets/ada7142a-0c48-46eb-8035-b35e96fa17e5">

Possible way to implement count of votes for given choices:

```python
def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return Vote.objects.filter(choice=choice).count()

```


