<h1>Microsoft Entra ID Identity and Access Management</h1>


<h2>Description</h2>
This project demonstrates practical experience with Microsoft Cloud resources, specifically Entra ID, a leading IAM infrastructure platform, to manage user access, enable Single Sign-On (SSO) to other SaaS apps, and secure logins to Microsoft 365. It also provided hands-on experience with features like Conditional Access, Identity Protection, Identity Governance, and lifecycle management, which are platform services for building identity solutions.
<br />
<br />
<h2>Key Activities & Skills Demonstrated:</h2>

- <b2> Passwordless Authentication. </b2>
- <b2> Self-service password reset. </b2>
- <b2> Conditional Access Deployment. </b2>
- <b2> Risk Detection Monitoring. </b2>
- <b2> Entitlement Management (Catalogs & Access Packages). </b2>
- <b2> Access Reviews & Enterprise Apps.
 </b2>



<h2>Tools & Technologies:</h2>

- <b2> Identity Provider: Microsoft Entra ID (Premium P2 Trial) </b2>
- <b2> Infrastructure: Dedicated Microsoft Entra ID P2 Tenant [tag101.onmicrosoft.com] </b2>
- <b2> Authentication: Microsoft Authenticator, FIDO2 Security Keys </b2>
- <b2> Governance: Access Packages, Catalogs, Access Reviews, Privileged Identity Management (PIM) </b2>
- <b2> Security: Entra ID Protection, Conditional Access, Phishing-resistant MFA </b2>
- <b2> Monitoring: Entra ID Sign-in & Audit Logs </b2>
</b2>


<b>Outcome: </b>
</br>
<b2>This lab reinforced my ability to effectively use Microsoft Entra ID to manage user identities and access permissions, authentication and authorization, and privilege identity management to enforce the zero-trust identity architecture.</b2>
</br>



<h2>Lessons Learned: </h2>

- <b2> Break-Glass Account: During implementation, I learned the critical importance of excluding an emergency access account from CA policies to prevent a total lockout.  
</b2></b2>
- <b2> User Friction vs Security: Moving to passwordless increases security but requires a "Phased Rollout" to ensure users understand how to use the Authenticator app without confusion. </b2>
- <b2> Legacy Protocols are the Weakest Link: Blocking legacy authentication immediately stopped 75% of automated "password spray" attempts in the audit logs. </b2>
- <b2> SSPR: Configuring SSPR for users helped reduce the task load on helpdesk administrators, allowing them to focus on more important security tasks. </b2>

</b2>

For a detailed breakdown of the technical implementation, specific configurations, and in-depth analysis, please refer to the [Full Project Report](https://github.com/TaiwoG1/EntraIDiam/blob/main/Entra%20ID%20IAM%20Project.pdf) <br />
