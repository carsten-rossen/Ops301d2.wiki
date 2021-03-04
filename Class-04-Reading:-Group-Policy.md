* Group policy is a Windows feature that lets the network admins control the advanced settings of users and groups in the active directory. It is a centralized place to configure settings, applications, and operating systems.
* Group policy is useful in preventing data breaches 
* Group Policy Object (GPO): a group of settings that are created using the Microsoft Management Console (MMC).
* GPOs are associated with AD containers (so users, domains, OUs, etc)
* Using the MMC, you can create GPOs to define things such as security options and software installation.
* GPOs are applied in this order: 
  1. local policies
  2. site policies
  3. domain policies
  4. OU policies
* GPOs help plug the gaps in security that Windows comes with out of the box.
* Now for a few benefits of GPOs
  * password policy: GPOs can be used to set password requirements (such as length, strength, and expiration times)
  * systems management: save yourself some time by using GPOs to configure new computers and users
  * health checking: use GPOs to deploy updates and patches to minimize security threats
* A deep understanding of PowerShell will be EXTREMELY useful when using Group Policy




https://www.lepide.com/blog/what-is-group-policy-gpo-and-what-role-does-it-play-in-data-security/ 