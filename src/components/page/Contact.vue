<template>
  <div class="content-wrapper" style="min-height: 2646.8px">
    <section class="content-header">
      <div class="container-fluid">
        <div class="row mb-2">
          <div class="col-sm-6">
            <h1>Contact</h1>
            <p class="text-muted mb-0">
              We would love to hear from you. Reach out and we will respond
              shortly.
            </p>
          </div>
          <div class="col-sm-6">
            <ol class="breadcrumb float-sm-right">
              <li class="breadcrumb-item">
                <router-link :to="{ name: 'Dashboard' }">Home</router-link>
              </li>
              <li class="breadcrumb-item active">Contact</li>
            </ol>
          </div>
        </div>
      </div>
    </section>

    <section class="content">
      <div class="container-fluid">
        <div class="row">
          <div class="col-lg-8">
            <div class="card shadow-sm border-0">
              <div class="card-body p-4">
                <div class="row">
                  <div class="col-md-6 mb-4">
                    <div class="border rounded p-3 h-100">
                      <div class="d-flex align-items-center mb-3">
                        <div
                          class="rounded-circle bg-primary text-white d-flex align-items-center justify-content-center"
                          style="width: 44px; height: 44px"
                        >
                          <i class="fas fa-map-marker-alt"></i>
                        </div>
                        <div class="ml-3">
                          <h5 class="mb-0">Visit us</h5>
                          <p class="mb-0 text-muted">123 Innovation Street</p>
                        </div>
                      </div>
                      <p class="mb-0 text-muted">
                        Our team is based in a creative hub, ready to help with
                        your next idea.
                      </p>
                    </div>
                  </div>

                  <div class="col-md-6 mb-4">
                    <div class="border rounded p-3 h-100">
                      <div class="d-flex align-items-center mb-3">
                        <div
                          class="rounded-circle bg-success text-white d-flex align-items-center justify-content-center"
                          style="width: 44px; height: 44px"
                        >
                          <i class="fas fa-phone-alt"></i>
                        </div>
                        <div class="ml-3">
                          <h5 class="mb-0">Call us</h5>
                          <p class="mb-0 text-muted">010 200 800</p>
                        </div>
                      </div>
                      <p class="mb-0 text-muted">
                        Available Monday to Friday from 8am to 6pm.
                      </p>
                    </div>
                  </div>
                </div>

                <form class="mt-4">
                  <div class="row">
                    <div class="col-md-6 form-group">
                      <label>Full name</label>
                      <input
                        type="text"
                        class="form-control"
                        placeholder="Jane Doe"
                      />
                    </div>
                    <div class="col-md-6 form-group">
                      <label>Email address</label>
                      <input
                        type="email"
                        class="form-control"
                        placeholder="math.salam@gaelmi.com"
                      />
                    </div>
                  </div>
                  <div class="form-group">
                    <label>Subject</label>
                    <input
                      type="text"
                      class="form-control"
                      placeholder="How can we help?"
                    />
                  </div>
                  <div class="form-group">
                    <label>Message</label>
                    <textarea
                      rows="5"
                      class="form-control"
                      placeholder="Tell us about your project or question..."
                    ></textarea>
                  </div>
                  <button type="submit" class="btn btn-primary px-4">
                    Send Message
                  </button>
                </form>
              </div>
            </div>
          </div>

          <div class="col-lg-4">
            <div class="card shadow-sm border-0">
              <div class="card-body">
                <h4 class="mb-3">Let’s talk</h4>
                <p class="text-muted">
                  Whether you need a quick answer or a complete build, our team
                  is here to help.
                </p>

                <ul class="list-unstyled">
                  <li class="media mb-3">
                    <i class="fas fa-envelope mt-1 mr-3 text-primary"></i>
                    <div class="media-body">
                      <h6 class="mb-0">Email</h6>
                      <span class="text-muted">hello@company.com</span>
                    </div>
                  </li>
                  <li class="media mb-3">
                    <i class="fas fa-phone-alt mt-1 mr-3 text-primary"></i>
                    <div class="media-body">
                      <h6 class="mb-0">Phone</h6>
                      <span class="text-muted">010 200 800</span>
                    </div>
                  </li>
                  <li class="media">
                    <i class="fas fa-clock mt-1 mr-3 text-primary"></i>
                    <div class="media-body">
                      <h6 class="mb-0">Support Hours</h6>
                      <span class="text-muted"
                        >Mon – Fri, 8:00 AM – 6:00 PM</span
                      >
                    </div>
                  </li>
                </ul>

                <a href="#" class="btn btn-outline-primary btn-block mt-3">
                  <i class="fab fa-twitter mr-2"></i> Follow us
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>
