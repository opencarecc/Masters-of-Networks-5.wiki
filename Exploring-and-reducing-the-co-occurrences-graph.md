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

* When `n = 2`,

