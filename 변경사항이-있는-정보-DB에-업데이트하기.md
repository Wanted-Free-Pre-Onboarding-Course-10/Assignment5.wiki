## 문제
### 변경사항을 어떻게 DB에 업데이트할까?
- 변경사항을 DB에 업데이트를 하는 방식에 대해서 고민하게 되었다.
- 우리가 고민한 선택지는 두가지였다. 먼저 API에서 받아오는 모든 데이터를 우리의 DB에다가 그대로 덮어쓰는 방식이었고, 다음은 변경사항이 있는 부분만 필터를 해서 업데이트를 하는 방법이었다. 

### API에서 받아오는 모든 데이터를 우리의 DB에다가 그대로 덮어쓰는 방식
- 먼저 API에서 받아오는 모든 데이터를 그대로 덮어쓰는 방법이 코드적으로는 훨씬 쉬웠다. 또한, 현재 API에서 받아오는 데이터의 양이 145개밖에 되지 않았기 때문에 이것을 받아오는대로 일일히 업데이트를 하는 것도 큰 문제가 없다고 판단하였다.
- 이에 대한 코드는 다음과 같다. 

```ts
  async getData() {
    const options = {
      url: `https://api.odcloud.kr/api/3074271/v1/uddi:cfc19dda-6f75-4c57-86a8-bb9c8b103887?serviceKey=${process.env.SERVICE_KEY}&page=1&perPage=1000`,
      method: 'GET',
    };

    request(options, async (error, response, body) => {
      if (!error && response.statusCode == 200) {
        for (const subject of JSON.parse(body).data) {
          const found = await this.subjectRepository.findOne({ number: subject[SUBJECT_NUMBER] });
          if (subject[SUBJECT_NUMBER] === found.number) {
            
            const convertedSubject = {
              name: subject[SUBJECT_NAME],
              number: subject[SUBJECT_NUMBER],
              period: subject[SUBJECT_PERIOD],
              range: subject[SUBJECT_RANGE],
              type: subject[SUBJECT_TYPE],
              agency: subject[SUBJECT_AGENCY],
              step: subject[SUBJECT_STEP],
              targetCount: subject[SUBJECT_TARGET_COUNT],
              department: subject[SUBJECT_DEPARTMENT]
            }
          try {
            const createdSubject = this.subjectRepository.create(convertedSubject)
            await this.subjectRepository.save(createdSubject);
          } catch (error) {
            console.log(error);
          }
          }  
        }
      }
    })
  }
```


### 변경사항이 있는 부분만 필터를 해서 업데이트를 하는 방식
- 이 방법이 아무리 고민해도 이전의 방법보다 더 합리적이고 자원의 소모가 덜 될 것 같다는 점에서 결국에는 이 방법을 선택하였다. 
- 코드는 다음과 같다.
```ts
 @Cron(CronExpression.EVERY_12_HOURS)
  async upDateData() {
    const options = {
      url: `https://api.odcloud.kr/api/3074271/v1/uddi:cfc19dda-6f75-4c57-86a8-bb9c8b103887?serviceKey=${process.env.SERVICE_KEY}&page=1&perPage=1000`,
      method: 'GET',
    };
    request(options, async (error, response, body) => {
      if (!error && response.statusCode == 200) {
        const result = JSON.parse(body).data;
        for (const subject of result) {
          const found = await this.subjectRepository.findOne({
            number: subject[SUBJECT_NUMBER],
          });
          if (found) {
            for (const [key] of Object.entries(found)) {
              if (found[key] !== subject[SUBJECT_NUMBER]) {
                await this.subjectRepository.update(
                  { number: subject[SUBJECT_NUMBER] },
                  this.getSubject(subject),
                );
                break;
              }
            }
          } else {
            const newSubject = this.subjectRepository.create(
              this.getSubject(subject),
            );
            await this.subjectRepository.save(newSubject);
          }
        }
      }
    });
  }

  getSubject(subject) {
    return {
      name: subject[SUBJECT_NAME],
      number: subject[SUBJECT_NUMBER],
      period: subject[SUBJECT_PERIOD],
      range: subject[SUBJECT_RANGE],
      type: subject[SUBJECT_TYPE],
      agency: subject[SUBJECT_AGENCY],
      step: subject[SUBJECT_STEP],
      targetCount: subject[SUBJECT_TARGET_COUNT],
      department: subject[SUBJECT_DEPARTMENT],
    };
  }
```