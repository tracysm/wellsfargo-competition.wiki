***Welcome to Bank D's page!***  
First you can see these two pictures below of the Average Very Positive Sentiment Scores of Bank D and the Average Very Positive Sentiment Scores of Bank D.  
  
![PosBANKd](http://i.imgur.com/AlkqlA1.png) 
  
![](http://i.imgur.com/VQhwyeF.png)   
  
Fees, Jobs, Online, and Service are more positive than negative in the sentiment scores which is a really good thing.  
  
AS expected, Fraud is a lot higher on the negative sentiment charts but ATM is almost equal if you compare both, and investment is actually more negative than positive. Investment is a key thing to choosing which bank you want to put your investments in and if it has more negative comments than positive, the company Bank D should definitely look into this and try to make it better.   
  
Below is some code to help you understand how these average negative and positive sentiment scores were calculated.  
  
```
# barplot of average very positive
label_pos = ddply(scores, .(label), summarise, mean_pos=mean(very.pos))
label_pos$labels <- reorder(label_pos$label, label_pos$mean_pos)

ggplot(label_pos, aes(x = factor(label), y = mean_pos, fill=label)) +
  geom_bar(stat="identity") +
  scale_fill_manual(values=cols[order(df.plot$meanscore)]) +
  labs(title = "Topics's Average Very Positive Sentiment Score  of BankD") + 
  xlab('Topic') + ylab('Average Score')

# barplot of average very negative
label_neg = ddply(scores, .(label), summarise, mean_neg=mean(very.neg))
label_neg$labels <- reorder(label_neg$label, label_neg$mean_neg)

ggplot(label_neg, aes(x = factor(label), y = mean_neg, fill=label)) +
  geom_bar(stat="identity") +
  scale_fill_manual(values=cols[order(df.plot$meanscore)]) +
  labs(title = "Topics's Average Very Negative Sentiment Score of BankD") + 
  xlab('Topic') + ylab('Average Score')
```
  