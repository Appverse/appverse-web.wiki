### Does Appverse Web have any special constraint for JPA development?

No. Appverse Web is an open source development platform and so our aim is to keep it as flexible and open as possible. You are free to develop anything that follows JPA specifications and the JPA provider of your choice. The only thing you have to take into account is that your integration models have to extend from a specific class (AbstractIntegrationBean or AbstractIntegrationAuditedBean - this is discussed in detail in other pages of this wiki). This is just an architectural decision in order to fulfill the layer isolation principle – nothing to do with JPA.

The development platform includes a top hierarchy JPA object that you can override in your implementation and provides basic fields that are often required in a database's model. However, you are not obliged to copy and extend this class in your project or use it as it is. You could create your own JPA hierarchy.

### Why it is advisable to have a JPA top hierarchy class?

This allows you to automatically inherit common attributes and methods in all your JPA integration model. There will always be common attributes such as the primary key attribute of your integration model (which in Appverse Web are referred to as DTOs) annotated with @Id or the ‘version’ field that you might have in case you choose an optimistic locking strategy.

Another example would be the typical audit information that you might want to add in all your data base tables: when the record was created, who created it, when it was last modified, etc.

### What's the Appverse Web Integration model hierarchy?

* <b>AbstractIntegrationBean.java</b> - Top hierarchy abstract bean common for Integration layer (both for JPA and other systems integration model objects). It is mandatory that all Integration model objects extend this class because an architectural decision in order to ensure layer isolation. It provides an automatic ‘toString()’ method and extends AbstractBean. Implements Serializable indirectly.

* <b>AbstractIntegrationAuditedBean.java</b> - This is a support abstract bean that you can extend if you want a convenient ‘audited’ bean included the fields: created (Date), createdBy (String), updated (Date), updatedBy (String), status (String) and version (long) that you can use for all sort of integration systems data model. Notice that does not contain any JPA annotation. The use of this class of the hierarchy it is optional and serves as a guide for your own integration bean implementation.

![Super classes](http://appverse.github.com/appverse-web/images/JPA001.png)

### How do I create my JPA data model?

In order to create your JPA data model you have two options; 1) Create your own JPA hierarchy, or, 2) use the provided an Appverse Web “template” class.

Take into account that the Appverse Web provided “template” class overrides ‘equals’ and ‘hashCode’ methods in order to properly manage non-cumulative and remove-orphan options in Dozer mappings (when you convert objects from business to integration layer). So, it is highly recommended to use the Appverse Web provided “template” class or to ensure you copy the methods implementation in your own JPA hierarchy.

The only thing you need to take into account is that your JPA DTOs need to extend the AbstractIntegrationBean super class. We recommend you create a JPA top hierarchy class for the reasons explained in previous sections.

The "template" method is based on the AbstractIntegrationAuditedJPABean class. Appverse web provides the class AbstractIntegrationAuditedJPABean that extends the already explained AbstractInterationAuditedBean for JPA models (providing necessary JPA annotations). 

It is recommended to use AbstractIntegrationAuditedJPABean in those cases where you want all its audit fields to be added to all your JPA DTOs. If you do not want to have this fields, you can create your own JPA hierarchy following the implementation of this class as a guide.

If you decide to use AbstractIntegrationAuditedJPABean, you need to copy this class in your project with the same package:

* org.appverse.web.framework.backend.persistence.model.integration.AbstractIntegrationAuditedJPABean

The reason why this is necessary is because this class is annotated with @MappedSuperclass. This is the way JPA allows you to implement hierarchy. All your JPA annotated DTOs require a ‘weaving’ process that consist of a manipulation of the byte-code of compiled java classes in order that the JPA provider can offer lazy loading, change tracking, fetch groups, and internal optimizations, etc. This implies that your @MappedSuperclass has to be compiled along with your project or you can have runtime errors - the compiler needs to know about the @MappedSuperclass it refers to at compile time to modify the bytecode of the class accordingly; this evidently means that you can't provide this class separately from your hierarchy - they're interrelated. 

Taking this into account, your hierarchy will look like in this example:

![How it should look!](http://appverse.github.com/appverse-web/images/JPA002.png)

UserDTO is a JPA DTO bean that extends AbstractIntegrationAuditedJPABean in your project.
As AbstractIntegrationAuditedJPABean is now in your project, you are able to modify it following the JPA specifications.

### Code Example

#### AbstractIntegrationAuditedJPABean in your own project (copied from the one provided)

```java

package org.appverse.web.framework.backend.persistence.model.integration;

import java.util.Date;

import javax.persistence.Column;
import javax.persistence.MappedSuperclass;
import javax.persistence.Temporal;
import javax.persistence.TemporalType;

import org.appverse.web.framework.backend.api.model.integration.AbstractIntegrationAuditedBean;

@MappedSuperclass
public abstract class AbstractIntegrationAuditedJPABean extends
		AbstractIntegrationAuditedBean {

	private static final long serialVersionUID = -2070164067618480118L;
	protected long id;

	// Always add condition "if (id == 0 || id != other.id)" so in case that
	// Dozer non-cummulative collections and remove-orphans in mappings works
	// fine
	@Override
	public boolean equals(Object obj) {
		if (this == obj) {
			return true;
		}
		if (obj == null) {
			return false;
		}
		if (getClass() != obj.getClass()) {
			return false;
		}
		AbstractIntegrationAuditedJPABean other 
                     = (AbstractIntegrationAuditedJPABean) obj;
		if (id == 0 || id != other.id) {
			return false;
		}
		return true;
	}

	@Override
	public void finalize() throws Throwable {

	}

	@Override
	@Temporal(TemporalType.TIMESTAMP)
	@Column(nullable = false)
	public Date getCreated() {
		return created;
	}

	@Override
	@Column(name = "CREATED_BY", nullable = false, length = 100)
	public String getCreatedBy() {
		return createdBy;
	}

	@Override
	@Column(nullable = false)
	public String getStatus() {
		return status;
	}

	@Override
	@Temporal(TemporalType.TIMESTAMP)
	public Date getUpdated() {
		return updated;
	}

	@Override
	@Column(name = "UPDATED_BY", length = 100)
	public String getUpdatedBy() {
		return updatedBy;
	}

	@Override
	@Column(nullable = false)
	public long getVersion() {
		return version;
	}

	// Required so that Dozer non-cummulative collections and remove-orphans in
	// mappings works fine
	@Override
	public int hashCode() {
		final int prime = 31;
		int result = 1;
		result = prime * result + (int) (id ^ id >>> 32);
		return result;
	}

	public void setId(long id) {
		this.id = id;
	}
}
```

#### UserDTO

```java
package com.gft.storefront.backend.model.integration;

import java.io.Serializable;
import java.util.ArrayList;
import java.util.List;

import javax.persistence.CascadeType;
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.JoinColumn;
import javax.persistence.JoinTable;
import javax.persistence.OneToMany;
import javax.persistence.Table;
import javax.persistence.TableGenerator;
import javax.persistence.Version;

import org.appverse.web.framework.backend.persistence.model.integration.AbstractIntegrationAuditedJPABean;


/**
 * The persistent class for the USER database table.
 */
@Entity
@Table(name = "USER")
public class UserDTO extends AbstractIntegrationAuditedJPABean implements
		Serializable {

	private static final long serialVersionUID = 1L;

	private String name;
	private String lastName;
	private String email;
	private String password;

	private boolean active = true;

	private List<RoleDTO> roles = new ArrayList<RoleDTO>();

	public UserDTO() {
	}

	@Column(nullable = false, unique = true, length = 40)
	public String getEmail() {
		return email;
	}

	@Id
	@TableGenerator(name = "USER_GEN", table = "SEQUENCE", pkColumnName = "SEQ_NAME", pkColumnValue = "USER_SEQ", valueColumnName = "SEQ_COUNT", initialValue = 1, allocationSize = 1)
	@GeneratedValue(strategy = GenerationType.TABLE, generator = "USER_GEN")
	public long getId() {
		return id;
	}

	@Column(nullable = false, length = 40)
	public String getLastName() {
		return lastName;
	}

	@Column(nullable = false, length = 40)
	public String getName() {
		return name;
	}

	@Column(nullable = false, length = 40)
	public String getPassword() {
		return password;
	}

	// unidirectional one-to-many association to ROLE
	@OneToMany(cascade = CascadeType.REFRESH)
	@JoinTable(name = "USER_ROLE", joinColumns = @JoinColumn(name = "USER_ID"), inverseJoinColumns = @JoinColumn(name = "ROLE_ID"))
	public List<RoleDTO> getRoles() {
		return roles;
	}

	// @Version implies activate JPA Optimistic Locking for this object
	// Sometimes we will just annotate the parent entity of a more complex
	// structure so that we can "lock" the full object taking
	// into account a functional context. Then, when a child node is update we
	// will force the full object version to change
	// making the "lastUpdateBy" field = NULL. Then the EntityListener will
	// update the object to add the last updated by field. (Another option is to
	// annotate childs as well, but always force the update of the parent).
	// This allows to detect that if several users are working with an object
	// (with a complex structure) if the change something in the fields
	// we can apply optimistic locking at full object level.
	// Considerations: Batch updates and inserts does not work with entities
	// annotated with @version.
	// In this cases, the inserts and updates will be one at a time.
	// In summary, we need to study every considering:
	// 1. We want to "lock" (detect optimistic locking) at functional object
	// level (not per entity) and use the strategy previously explained
	// 2. We need to use batch / insert updates or not
	@Override
	@Version
	public long getVersion() {
		return version;
	}

	@Column(nullable = false)
	public boolean isActive() {
		return active;
	}

	public void setActive(final boolean active) {
		this.active = active;
	}

	public void setEmail(final String email) {
		this.email = email;
	}

	public void setLastName(final String lastName) {
		this.lastName = lastName;
	}

	public void setName(final String name) {
		this.name = name;
	}

	public void setPassword(final String password) {
		this.password = password;
	}

	public void setRoles(final List<RoleDTO> roles) {
		this.roles = roles;
	}
}

```

