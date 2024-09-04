## Iteration 1 Domain Model
![Domain Model](https://media.discordapp.net/attachments/858878993381720094/1278185911787716660/IMG_4187.jpg?ex=66cfe2e4&is=66ce9164&hm=6b465787c24671fcf053c12a9c62c8ed027b92b5e2eb1e63c0c18f0f2c0bb83c&=&format=webp&width=362&height=467)

The diagram shows the relationship of Question model that contains question_text and pub_date. In the same time, the Choice model contains choice_text and vote. Moreover, the Question and Choice has a relationship of association which can be implemented in one to many or many to one direction.

## Iteration 2 Domain Model
![Domain Model](https://media.discordapp.net/attachments/858878993381720094/1279284545497333760/IMG_4197.jpg?ex=66d3e213&is=66d29093&hm=129e84c49b36d84f700e02c2dfca08b440b5456a5950fce6b150aee7b5fee8d2&=&format=webp&width=362&height=467)

This diagram added one more attribute for Question which is end_date because we implemented end_date in this iteration.

## Iteration 3 Domain Model
![Domain Model](https://media.discordapp.net/attachments/858878993381720094/1280882743097430046/image.jpg?ex=66d9b283&is=66d86103&hm=bf3a51514489efb9ac9fbd24b8dea0d2233edb10c8a8b3b6eba0fc3a04cd8668&=&format=webp&width=362&height=467)

We count the number of votes for a specific choice by counting through the built-in vote_set that is inverse direction from Vote --> Choice.
```
def votes(self):
    """Return the votes of the choice"""
    return self.vote_set.count()
```