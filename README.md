## Spring-k8s-cronjob
This application demonstrates how to schedule any job manually using spring boot application and also using kubernetes cron jobs.

### A. Scheduling through Spring Boot
Mark the `generateReportAndSendEmail()` method with `@Scheduled(cron = "0 */1 * * * *")` to schedule through Spring Boot application manually.

```bash
    @Scheduled(cron = "0 */1 * * * *") #runs for every one minute
    public void generateReportAndSendEmail() {
      .....
    }
```


### B. Scheduling through Kubernetes CRON job
Comment the `@Scheduled(cron = "0 */1 * * * *")` on the `generateReportAndSendEmail()` as we use k8s cron for scheduling.
Also create a secrets file and store the MAIL_PASSWORD as we are passing it as environment variable.


1. Build the application.

   ```bash
   mvn clean install
   ```

2. Start the Minikube server.

   ```bash
   minikube start --driver=vfkit
   ```

3. Create the Docker image and copy it to Minikube's container runtime.

   ```bash
   docker build -t k8s-cronjobs:1.0 .
   minikube image load k8s-cronjobs:1.0
   ```

4. Apply the Secret and CronJob objects, then validate the CronJob.

   ```bash
   kubectl apply -f mail-secrets.yaml
   kubectl apply -f k8s.yaml
   kubectl get cronjob
   ```

5. Start the Minikube dashboard.

   ```bash
   minikube dashboard
   ```

6. Delete the CronJob and stop Minikube.

   ```bash
   kubectl delete cronjob reporting-job
   minikube stop
   ```
