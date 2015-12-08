**Welcome to Bank B's Page!**  
First you can see these two pictures below of the Average Very Positive Sentiment Scores of Bank B and the Average Very Positive Sentiment Scores of Bank B.     
![PosBankB](http://i.imgur.com/C61c86h.png)  
  
![NegBankB](http://i.imgur.com/f6LllJZ.png)  
Surprisingly, Bank B has a very high positive sentiment score of Fees.. which for example can mean that they are good at reversing fees, giving small fees, or explaining why they have fees. Job is also very high which is normal for most banks.  
  
Bank B has the highest of all Bank's in the area of fraud. This is common for most Banks to have a lot of negative comments in fraud but Bank B being the highest should be something the company should look into.  
   
  
Below, you can see some of the code used to create these positive and negative graphs.  
   
```
R 
# This scans through data for positive and negative characters
pos <- scan('positive-words.txt',what='character',comment.char=';')
neg <- scan('negative-words.txt',what='character',comment.char=';')
# barplot of average very positive
label_pos = ddply(scores, .(label), summarise, mean_pos=mean(very.pos))
label_pos$labels <- reorder(label_pos$label, label_pos$mean_pos)

ggplot(label_pos, aes(x = factor(label), y = mean_pos, fill=label)) +
  geom_bar(stat="identity") +
  scale_fill_manual(values=cols[order(df.plot$meanscore)]) +
  labs(title = "Topics's Average Very Positive Sentiment Score  of BankB") + 
  xlab('Topic') + ylab('Average Score')

# barplot of average very negative
label_neg = ddply(scores, .(label), summarise, mean_neg=mean(very.neg))
label_neg$labels <- reorder(label_neg$label, label_neg$mean_neg)

ggplot(label_neg, aes(x = factor(label), y = mean_neg, fill=label)) +
  geom_bar(stat="identity") +
  scale_fill_manual(values=cols[order(df.plot$meanscore)]) +
  labs(title = "Topics's Average Very Negative Sentiment Score of BankB") + 
  xlab('Topic') + ylab('Average Score')
```
