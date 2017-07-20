```
goodids = []
allids = []
previd, prevsheet = None, None
for line in open("/Users/azoff/Desktop/list").read().splitlines():
    thisid, thissheet = line.split(" - ")
    if thisid == previd and thissheet == 'B' and prevsheet == 'A':
        goodids.append(thisid)
    allids.append(thisid)
    previd, prevsheet = thisid, thissheet

difference = [int(i) for i in list(set(allids) - set(goodids))]
difference.sort()
print(difference)
```