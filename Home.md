**Wells Fargo Competition**  
In this Wells Fargo Competition we were to separate the comments from the data we received from Wells Fargo that was online statements involving 4 Banks- **Bank A, Bank B, Bank C, and Bank D** from Twitter and Facebook.. Then, each was to be separated into **positive** or **negative** so it could be visible which bank had the most positive statements about it and which had the most negative statements about it. In society today, the internet and everything posted online is very important. A negative or positive statement about a bank can spread MUCH faster on social media rather than just spreading it by mouth. Different companies have to take this into consideration when trying to fix problems, understand the way their customers think about them, and understand how to attract more customers. The point of this website is to help companies understand what certain things about the companies are said in a positive or negative way and to help predict in the future what will be said, and what can be fixed.  
This specific plot graph below shows the positive sentiment scores from each Bank. The higher the score, the more positive things said about the bank- **Bank A ** being the highest. Also, here is some of the code used to create the plot graph.  
```
 meanscore = tapply(scores$score, scores$label, mean)
df.plot = data.frame(label=names(meanscore), meanscore=meanscore)
df.plot$labels <- reorder(df.plot$label, df.plot$meanscore)

ggplot(df.plot, aes(x = factor(labels), y = meanscore, fill=labels)) +
  geom_bar(stat="identity") +
  scale_fill_manual(values=cols[order(df.plot$meanscore)]) +
  labs(title = "Topics's Average Sentiment Score") + 
  xlab('Topic') + ylab('Average Score')  
```
![Average Sentiment](http://i.imgur.com/DQ3hz4P.png)
Above is just the average sentiment score.. below is the negative sentiment score, putting **Bank B** at the highest, or the most negative comments.   
![Average Neg Sentiment](http://i.imgur.com/vXfxtHu.png)  
Another thing we did that may have worked better if we had more time is labeling a random 1000, out of the hundreds of thousands of comments, by hand.  
The labels I used are:  
1. Spam- Spam will be taken out of the coding because it is unnecessary and not helpful in predicting whether someone will say something positive or negative about a bank.  
2. Online- Online includes the many complaints or compliments about the apps, online banking, online checks, etc.  
3. Money- A kind of vague label but includes anything to do with checks, deposits, ATMs, withdrawals, cash, etc.  
4. Service- Anything to do with phone calls with a bank employee, long/short phone calls, long/short wait time, negative/positive comments about employees, responses from service back to customer, etc.  
5. Fraud- Anything about money being taken out that wasn't supposed to, cards being compromised, fraud notifications, etc. Almost all fraud labels are negative.  
6. Job- Anything to do with a specific bank at a specific location or someone being hired/having an interview at a place.  
7. Promo- promoting a specific bank, building of bank, area bank is in, etc. Mostly positive comments.  
So, to do this my group put 1000 statements about the Banks into a google document and went and read all 1000 of them and labeled them according to what we thought they would create. I think with more time this would've maybe worked if we could fix the code and maybe label more.  
Instead, because this didn't work I used key words to pull specific statements out of the codes.  
The key words I used are:  
1. ATM-any statement/comment that has the word "ATM" in it, whether it be positive or negative.  
2. Fees-any statement/comment that has the word "fees" in it, whether it be positive or negative.  
3. Fraud-any statement/comment that has the word "fraud" in it, whether it be positive or negative.  
4. Investment- any statement/comment that has the word "investment" in it, whether it be positive or negative.  
5. Job- any statement/comment that has the word "job" in it, whether it be positive or negative.  
6. Online- any statement/comment that has the word "online" in it, whether it be positive or negative.  
7. Service- any statement/comment that has the word "service" in it, whether it be positive or negative.  
These, instead of the labels, made it much more specific because instead of trying to read the labels and decide what they meant, (and maybe make mistakes while labeling them) and instead go through all of the data and automatically find anything with that specific word in it. This below is the main average sentiment score of all the banks.  
![Average Sentiment Scores with Special Topics](http://i.imgur.com/F859mU9.png)  
This is the code of how to find the average sentiment score of all the banks and how to split up the data with the code words.  
```
# boxplot
library(ggplot2)
#Bank's Sentiment Scores
ggplot(scores, aes(x=bankid, y=score, group=bankid)) +
  geom_boxplot(aes(fill=bankid)) +
  scale_fill_manual(values=cols) +
  geom_jitter(colour="gray40",position=position_jitter(width=0.2), alpha=0.3) +
  labs(title = "Bank's Sentiment Scores") + 
  xlab('Bank') + ylab('Sentiment Score')

# barplot of average score
meanscore = tapply(scores$score, scores$bankid, mean)
df.plot = data.frame(bankid=names(meanscore), meanscore=meanscore)
df.plot$bankids <- reorder(df.plot$bankid, df.plot$meanscore)

ggplot(df.plot, aes(x = factor(bankids), y = meanscore, fill=bankids)) +
  geom_bar(stat="identity") +
  scale_fill_manual(values=cols[order(df.plot$meanscore)]) +
  labs(title = "Average Sentiment Score") + 
  xlab('Bank') + ylab('Average Score') 
```


