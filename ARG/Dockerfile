# FROM almalinux:9

# ARG course="docker" \
#     trainer="siva" \
#     duration="10hrs"
# ENV course=${course} \
#     trainer=${trainer}

# RUN echo "course is: ${course}, Trainer is: ${trainer}, Duration is: ${duration}"
# CMD ["sleep", "200"]

# 2nd instructions

ARG version
FROM almalinux:${version:-9}

ARG course="docker" \
    trainer="siva" \
    duration="10hrs"
ENV course=${course} \
    trainer=${trainer}

RUN echo "course is: ${course}, Trainer is: ${trainer}, Duration is: ${duration}, Version: ${version}"
CMD ["sleep", "200"]