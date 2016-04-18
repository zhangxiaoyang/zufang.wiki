Dependencies installation
---

zhaoxinwo is written in native Python. We use MongoDB store data. So you need to install Python2.7 and MongoDB first: `sudo apt-get install python2.7-dev python-pip mongodb gawk`

Then install the Python libraries via requirements file: `pip install -r requirements`.

*Virtualenv is recommended for isolating your development environment.*


Starting zhaoxinwo service
---

You should create `link.meta` file use the following scripts. zhaoxinwo's spider will only scrape data after `$NOW`.

```
mkdir -p ./link-spider/output; NOW=$(date +%s); echo '{"douban:257523": {"reply_time": '"$NOW"'}, "douban:sweethome": {"reply_time": '"$NOW"'}, "douban:262626": {"reply_time": '"$NOW"'}, "douban:279962": {"reply_time": '"$NOW"'}, "douban:242806": {"reply_time": '"$NOW"'}, "douban:fangzi": {"reply_time": '"$NOW"'}, "douban:26926": {"reply_time": '"$NOW"'}, "douban:beijingzufang": {"reply_time": '"$NOW"'}, "douban:334449": {"reply_time": '"$NOW"'}, "douban:276176": {"reply_time": '"$NOW"'}}' > ./link-spider/output/link.meta
```

Then, only one command is required to start zhaoxinwo service: `bash run.sh`.

*Setting up zhaoxinwo service to run at 23：00 every day by adding `00 23 * * * cd $REPO && nohup bash run.sh &` to cron jobs is recommended.*


Starting zhaoxinwo website
---

Running `cd ui && ./run_server.sh` will start website at port 8090.


Data exporting/importing
---

Export data to $SOMEWHERE: `./adapter.sh export $SOMEWHERE`

Import data from $SOMEWHERE: `./adapter.sh import $SOMEWHERE`