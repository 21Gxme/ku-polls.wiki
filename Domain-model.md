## ku-polls Domain model 

<img width="768" alt="image" src="https://github.com/21Gxme/ku-polls/assets/113856957/bbcb40c2-3a6e-4565-a386-52b42d8b83a1">


The image depicts the domain model of the project, which consists of four primary entities:

* `Question`: A query presented for users to answer, with specific start and end dates.
* `Choice`: The available options provided for a particular question.
* `Vote`: The selection made by a user from the given choices.
* `User`: An individual with an account, eligible to participate in the voting process.

If you can't view the image, please ensure you're using light mode.

## Relationships

1. **Question to Choice**: Each Question can present several Choices, forming a one-to-many relationship.
2. **Choice's Link to Question**: Every Choice is tied to just one Question.
3. **Vote**: A Vote connects a User to a Choice, indicating their selection.
4. **User**: Users can cast multiple Votes for different Choices across various Questions.
