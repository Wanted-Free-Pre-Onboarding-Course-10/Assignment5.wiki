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
- 위의 코드는 기존의 데이터베이스에 데이터가 변경사항이 없는데도 save를 통해 데이터베이스와 커넥션하고있습니다. 아무리 배치시스템이지만 데이터베이스와의 연결자원을 아낄수 있다면 최대한 아끼는게 좋다고 생각하여 변경사항이 실제 있을때만 데이터베이스에 커넥션이 이루어지게 로직을 바꾸었습니다.
- 해당 코드는 기존에 데이터베이스에 있는 임상연구 정보는 업데이트하고 새로운 정보는 데이터베이스에 데이터를 새로 추가하는 로직입니다.
- 코드는 다음과 같다.

## 아래의 사진은 배치시스템이 5초마다 작동하는 사진입니다. gif로 변경해서 그런지 5초보다 조금 더 기다려주시면 배치시스템 작동으로 인해 일정하게 데이터를 업데이트하는것을 확인하실수있습니다.

![fivesecond](https://user-images.githubusercontent.com/44861205/142035369-41976bdb-b1f9-4db2-a904-92823420953a.gif)

유저의 요청이 비교적 적게들어오거나 서버의 자원이 비교적 충분할때 배치시스템을 작동시켜야한다고 생각했습니다.

또한 공공데이터포털의 임상실험 데이터의 최초등록일이 4년전이고 수정일도 4년전이여서 그냥 해당 API가 업데이트가 없는것인지 임상연구의 변경사항이 별로 없는것인지 판단할수가 없었습니다.

따라서 최소 1시간마다 배치작업을 통해 주기적으로 임상연구의 데이터를 업데이트를 할거라고 판단하지 않아서 12시간마다 공공 API에 정보를 요청하고 **Database에 이미 있는 데이터는 수정하고, 새로운 임상연구 데이터는 데이터베이스에 새로운 데이터로 저장하는 방식으로 로직**을 작성하였습니다.

위와 같은 시간은 서비스마다 다르므로 

```ts
  @Cron(CronExpression.EVERY_12_HOURS)
  async updateData() {
    const options = {
      url: `https://api.odcloud.kr/api/3074271/v1/uddi:cfc19dda-6f75-4c57-86a8-bb9c8b103887?serviceKey=${process.env.SERVICE_KEY}&page=1&perPage=1000`,
      method: 'GET',
    };
    request(options, async (error, response, body) => {
      if (!error && response.statusCode == 200) {
        const result = JSON.parse(body).data;

        for (const subject of result) {
          const found = await this.subjectRepository.findSubjectByNumber(
            subject,
            SUBJECT_NUMBER,
          );
          if (found) {
            for (const [key] of Object.entries(subject)) {
              if (
                found[this.getKoreaSubjectProperty(key)].toString() !==
                subject[key]
              ) {
                await this.subjectRepository.updateSubject(
                  subject,
                  SUBJECT_NUMBER,
                  this.getSubject(subject),
                );
                break;
              }
            }
          } else {
            const newSubject = this.subjectRepository.create(
              this.getSubject(subject),
            );
            await this.subjectRepository.createSubject(newSubject);
          }
        }
      } else throw error;
    });

    return '업데이트를 성공했습니다.';
  }
```