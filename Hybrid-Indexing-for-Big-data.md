Imagine you have unlimited GPU memory space. 

To test memcpy overhead, query가 무조건 gpu에 있는 데이터를 엑세스하게 하면 baseline
Skewed dist이 uniform이랑 시간이 비슷하면 오버헤드 가 적다
자주 엑세스 되는 애들은 쥐피유에 머무르게?(hash function)

Chunk size should be flexible(changed frequently) depending on both host and device system properties

