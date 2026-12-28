# Day 01 - Troubleshooting ImagePullBackOff, ErrImagePull

---

## Objective

- To learn how to troubleshoot ImagePullBackOff or ErrorImagePull errors in a kubernetes cluster.

---

## What I Learned

- This error is caused by misspelled image name, non-existence tag, registry outage, missing registry credentials.

---

## What I Built / Practiced

- I practised three ways to troubleshoot this error: 
- - 1) check pod status: kubectl get pod
- - 2) Inspect event: kubectl describe pod <pod-name>
- - 3) Verify Configured Image: kubectl get deployment broken-app -o yaml

---

## Challenges Faced

- To edit the deployment using VIM was challenging. So I switched over to NANO: export KUBE_EDITOR="nano"

---

## Key Takeaways
- To handle this errors, I was able to get, and describe pods; and edit the deployment.
- 

---

## Resources

- Google

---

## Output

(Include links, screenshots, code snippets, or results)

---

Image Pull Back Off: non-existence tag

![alt text](image-3.png)

Error Image Pull: misspelled image name

![alt text](image.png)

---

Result for Image Pull Back Off

![alt text](image-1.png)

Result for Error Image Pull

![alt text](image-2.png)