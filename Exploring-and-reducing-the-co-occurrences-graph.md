In the co-occurrences graph (or tag-tag network) two ethnographic tags are connected to each other if they co-occur in the same piece of content. In opencare at the time of Masters of Networks 5 (late November 2016) there were about 2,500 annotations involving  587 tags. The complete co-occurrences graph is very dense (~ 7,500 edges) and unreadable. The full conversation includes 324 posts, 1,470 comments for a total of 360,000 words. 

We set out to do two things:

1. Use the co-occurrences graph as a way to explore the patterns of association across ethno tags throughout the opencare conversation. 
2. Reduce the co-occurrences graph to provide an intuitive, high-level description of the opencare conversation.

##The co-occurrences graph as a gateway for exploring the conversation##

We used the ego network as our main tool of exploration:

![The ego network of "mental health"](https://github.com/opencarecc/Masters-of-Networks-5/blob/master/Filtered%20co-occurrence%20graph/Images/Ego-network-mental-health.jpeg) 

We agreed that this is a generative method. However, there is a difficulty: the unfiltered co-occurrences is too dense to explore. So, we explored instead filtered versions of the same. At the same time, when isolating an ego network it makes sense to re-surface *all* connections centered on the ego tag, including those who get filtered out. 

We also agreed that this way of exploring is conducive to "drilling down" to reading the post(s)/comment(s) behind the most interesting co-occurrence edges ("Why are people making the connection between "mental health" and "translation"?). 

##The reduced co-occurrences graph as a high-level description of the conversation##

We reduced the co-occurrences graph filtering for number of different users making the same co-occurrence at least `n` times. 

* When `n = 1` (not reduced) there are 587 tags connected by 7,489 co-occurrences.
* When `n >= 2` there are 261 tags connected by 944 co-occurrences
* When `n >= 3` there are 116 tags connected by 215 co-occurrences.
* When `n >= 4` there are 53 tags connected by 80 co-occurrences.

The graph reduced for `n >= 4` yields the clearest results for our data:

![The co-occurrences graph filtered by n>3](https://github.com/opencarecc/Masters-of-Networks-5/blob/master/Filtered%20co-occurrence%20graph/Images/Filtered_co-occurrences_%3E_3.png)

Edges are colour-coded for number of different authors making the same association between the two tags (redder edges encode more authors. The maximum number of different authors behind an edge is 8; in the filtered graph, the minimum value is of course 4). Nodes are size-coded for degree (number of connections) in the unreduced graph. 

There is clear structure in this graph. There are smaller connected components with two or three tags each; and a giant component. The latter is itself highly structured. There is a "mainland" to the west, where the most frequent co-occurrences are `migration-building relationships`, `migration-resource strain`, `resource strain-crisis` and `community based care-distributing care burden`. A "peninsula" to the west, formed of tags clustered around mental health, connects to the mainland only through one single tag, `skill sharing`. We can hazard several tentative conclusions, such us: 

1. Migration is seen by the opencare commmunity as the biggest care issue on the table. 
1. Migration is closely tied to several other care issues. It is almost as migration were a compounding factor.
1. Mental health and stress are clearly a major concern for this community. 
1. `skill sharing` (the only "bridge" between the mainland and the western "Island") is very central in this graph. 

