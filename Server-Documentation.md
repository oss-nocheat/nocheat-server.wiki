# 서버
flask로 웹서버를 구성합니다. 서버와 클라이언트는 동기화되며 녹음의 경우 항상 정확한 시작시간을 파일과 함께 전달합니다.

# API
RESTful하게 구성된 서버입니다.

## events
### socket `register`
학생을 서버의 전역 변수에 등록시킵니다.

data['name']: 등록될 학생의 이름입니다.

data['id']: 등록될 학생의 학번입니다.

성공적으로 등록 완료 시 `success` 이벤트를 발생시킵니다.

### socket `exam_join`
학생을 시험에 등록시킵니다.

data['examId']: 등록될 시험의 고유 id입니다.

성공적으로 등록 완료 시 `success` 이벤트를 발생시킵니다. 실패했을 경우, `fail`이벤트가 발생됩니다.

## REST
http로 통신하는 RESTful API입니다.
### `POST /exam`
시험 세션을 생성합니다.

{instructor: 교사 이름, name: 시험 이름}

성공 시 200 OK를 발생시킵니다.

### `GET /exam`
시험 세션들의 목록을 가져옵니다.

### `GET /exam/<exam_id>`
특정 ID를 가지는 시험 세션을 가져옵니다.

exam_id: 시험 세션의 ID

### `GET /exam/<exam_id>/examinees`
특정 시험의 참여자 목록을 가져옵니다.

{result: 학생들의 목록} 형태로 json을 반환합니다.

### `POST /exam/<exam_id>/join`

시험에 학생을 참여시킵니다.

시험을 찾을 수 없었던 경우 404를 반환합니다.

## generate_sound.py
### makeSound(key)
학생 1명의 출력할 소리신호의 정보를 해쉬를 이용하여 랜덤하게 결정합니다.

input: key-> 해시 암호화에 사용될 키이므로 사용자가 계속 변경하며 지정해주면 됩니다.
output: result(list)
result[0]: 1명의 소리를 구성할 주파수의 개수(int)
result[1]: 위의 소리 개수에 따른 소리크기 비율(합 10)(list)
result[2]: 각 소리의 주파수(list)

### generate_sound(key)
makeSound(key) 에서 만들어진 정보를 바탕으로 실제 소리신호를 생성합니다.
3~5개의 서로다른 주파수를 다른 비율로 합친 하나의 소리신호가 만들어집니다.

output: result(list)
result[0]: 1명의 소리를 구성할 주파수의 개수(int)
result[1]: 위의 소리 개수에 따른 소리크기 비율(합 10)(list)
result[2]: 각 소리의 주파수(list)

## audio_record.py
### find_mic_index()
본인 기기의 장치들의 index를 나열해줍니다. 그 중 마이크 장치의 index를 찾아냅니다.

### record()
원하는 시간 동안 마이크 장치를 통해 들어오는 음성을 녹음하여 wav파일로 저장합니다.
output : WAVE_OUTPUT_FILENAME(string)
WAVE_OUTPUT_FILENAME: 저장된 wav파일의 이름

## is_adjacent.py
### is_adjacent(soundfilename, makefreq, f, makede)
소리파일을 통해 얻은 정보로 주파수와 DB를 계산한 후 soundcheck객체인 f의 메소드 soundanalysis를 부른다.

## soundcheck.py
### Class Soundcheck
Soundcheck라는 Class이다. 이 Class의 객체은 soundanalysis()는 소리파일을 통해 들어온 소리를 비교해서 cheating을 한지 안 한지를 비교하는 함수이다.
