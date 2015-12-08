********Welcome to Bank A's page!********  
First you can see these two pictures below of the Average Very Positive Sentiment Scores of Bank A and the Average Very Positive Sentiment Scores of Bank A.   
![VPosBankA](http://i.imgur.com/SKIEDNY.png)  
  
![VNegBankA](http://i.imgur.com/IJfa55T.png)  
  
As you can see, in the positive charts, online and jobs are the highest, with service following close behind. Online being this high is a very good thing because if positive things are being said about the way the bank runs online, and we all know what happens online is a very big deal or this data wouldn't exist at all.  
In the negative chart, you can see how high fraud is, which is very expected.  
Make sure you look at the numbers on the side of the charts, just because one looks higher than another on the positive chart rather than the negative chart doesn't mean they actually are! The positive and negative comments about service are actually pretty equal though they don't really look it.  
  
Below is some code which can help you understand how these charts are made. In this code, anything after a # can explain to you what is going on.  
```
R # barplot of average very positive
label_pos = ddply(scores, .(label), summarise, mean_pos=mean(very.pos))
label_pos$labels <- reorder(label_pos$label, label_pos$mean_pos)

ggplot(label_pos, aes(x = factor(label), y = mean_pos, fill=label)) +
  geom_bar(stat="identity") +
  scale_fill_manual(values=cols[order(df.plot$meanscore)]) +
  labs(title = "Topics's Average Very Positive Sentiment Score  of BankA") + 
  xlab('Topic') + ylab('Average Score')

# barplot of average very negative
label_neg = ddply(scores, .(label), summarise, mean_neg=mean(very.neg))
label_neg$labels <- reorder(label_neg$label, label_neg$mean_neg)

ggplot(label_neg, aes(x = factor(label), y = mean_neg, fill=label)) +
  geom_bar(stat="identity") +
  scale_fill_manual(values=cols[order(df.plot$meanscore)]) +
  labs(title = "Topics's Average Very Negative Sentiment Score of BankA") + 
  xlab('Topic') + ylab('Average Score')
```


