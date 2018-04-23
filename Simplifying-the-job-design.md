The communication to Camunda BPMN related to external task is actually quite simple but looking into the details it causes a significant complexity to the Talend job if you want to have a permanently frequently call for new tasks and also a fail save communication.

### Previously Talend job design to fetch and lock tasks and complete them or send failure responses
![Talend job design working with external task before](https://github.com/jlolling/talendcomp_tCamundaExtTask/blob/master/doc/tCamundaExtTask_real_live_job_before.png)

### Talend job design (same function as above) using the tCamunda* components:
![Talend job design working with external task now](https://github.com/jlolling/talendcomp_tCamundaExtTask/blob/master/doc/tCamundaExtTask_real_live_job_now.png)

For every communication we have a dedicated component which includes all functionality.
The extract variable function is integrated in the tCamundaExtTaskFetchAndLock component.
The retry function and the repeat function is also included.

|Kind of request|Component                  |
|---------------|---------------------------|
|Fetch and Lock |tCamundaExtTaskFetchAndLock|
|Complete       |tCamundaExtTaskComplete    |
|Failure        |tCamundaExtTaskFailure     |
|BPMN Error     |tCamundaExtTaskBpmnError   |
|Unlock         |tCamundaExtTaskUnlock      |

Because all components using the same http client connection, at the end of the job this connection needs to be closed with tCamundaExtTaskClose component.