**Welcome to Bank C's Page!**  
First you can see these two pictures below of the Average Very Positive Sentiment Scores of Bank C and the Average Very Positive Sentiment Scores of Bank C.  
  
![posbankc](http://i.imgur.com/c8r7k3N.png)  
  
![negbankc](http://i.imgur.com/Jg27NVY.png)  
  
Here you can see in the average positive sentiment scores for Bank C that jobs, online, and service are the highest which is a good thing, especially service and online being high because those are two of the most important things to consider.   
  
In the average negative sentiment scores for Bank C you can see that fraud is very high, which means most of the negative comments about Bank C have to do with fraud. Also, though you may not notice, ATM is actually more negative than positive even though it doesn't look like it. This is definitely something Bank C's company should look into.  
  
  
Below is some code to help you see how these plot graphs are created.  
  
```
# how to create columns and the colors that represent them.
cols = c("red", "yellow", "magenta", "cyan", "blue", "green", "gray")
names(cols) = c("ATM", "Fees", "Fraud", "Investment","Job", "Online", "Service")

# boxplot
library(ggplot2)
#Topics's Sentiment Scores
ggplot(scores, aes(x=label, y=score, group=label)) +
  geom_boxplot(aes(fill=label)) +
  scale_fill_manual(values=cols) +
  geom_jitter(colour="gray40",position=position_jitter(width=0.2), alpha=0.3) +
  labs(title = "Topics's Sentiment Scores  of BankC") + 
  xlab('Topic') + ylab('Sentiment Score')

# barplot of average score
meanscore = tapply(scores$score, scores$label, mean)
df.plot = data.frame(label=names(meanscore), meanscore=meanscore)
df.plot$labels <- reorder(df.plot$label, df.plot$meanscore)

ggplot(df.plot, aes(x = factor(labels), y = meanscore, fill=labels)) +
  geom_bar(stat="identity") +
  scale_fill_manual(values=cols[order(df.plot$meanscore)]) +
  labs(title = "Topics's Average Sentiment Score  of BankC") + 
  xlab('Topic') + ylab('Average Score')
```